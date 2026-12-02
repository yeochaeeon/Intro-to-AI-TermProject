# Intro-to-AI-TermProject
한국어 반어법 탐지에서 순서 및 문맥 정보의 중요성 분석: MLP, RNN, Transformer 비교

인공지능개론(2026 Fall) 텀프로젝트 Track D(텍스트 분류)에 사용하는 데이터 저장소입니다.
대화의 마지막 발화가 반어(Sarcasm)인지 아닌지(Non-Sarcasm)를 분류합니다.

## 데이터 출처

이 저장소의 데이터는 아래 데이터셋을 가공한 것입니다. 원 데이터의 모든 권리는 원저작자에게 있습니다.

- **데이터셋:** KoCoSa (Korean Context-aware Sarcasm Detection Dataset)
- **논문:** Yumin Kim, Heejae Suh, Mingi Kim, Dongyeon Won, Hwanhee Lee. *KoCoSa: Korean Context-aware Sarcasm Detection Dataset.* LREC-COLING 2024.
  - ACL Anthology: https://aclanthology.org/2024.lrec-main.864/
  - arXiv: https://arxiv.org/abs/2402.14428
- **원본 저장소:** https://github.com/Yu-billie/KoCoSa_sarcasm_detection
- **Hugging Face:** https://huggingface.co/datasets/YuminKim/KoCoSa
- **원천 말뭉치 (논문 기준):** 국립국어원 메신저 말뭉치, 국립국어원 온라인 대화 말뭉치. 이 말뭉치에서 대화 상황을 추출한 뒤 GPT-4로 새 대화를 생성하고, 사람이 라벨을 붙였습니다.

## 라이선스 및 이용 범위

- 원본 저장소와 Hugging Face 페이지에는 라이선스가 명시되어 있지 않습니다 (2026-12-02 확인).
- 이 저장소는 **수업 과제(비상업적 교육 목적)로만** 사용합니다. 과제 노트북이 공개 URL로 데이터를 불러와야 해서 공개 저장소로 두었습니다.
- 원저작자가 요청하면 즉시 삭제하겠습니다.

## 파일 구성

| 파일 | 내용 | 개수 |
|---|---|---|
| `kocosa_context_train.csv` | 원본 train + dev | 11,787 |
| `kocosa_context_test.csv` | 원본 test (공식 test split 그대로) | 1,037 |

- 열: `text`, `label` (`Sarcasm` / `Non-Sarcasm`)
- `text` = 대화 맥락 + ` [RESPONSE] ` + 마지막 발화
- validation set은 과제 노트북이 train 파일에서 15%를 떼어 자동으로 만듭니다.

## 전처리

1. 원본 JSON(`KoCoSa_train/dev/test.json`)의 `Context`와 `Response`를 이어 붙여 `text`를 만들었습니다. 맥락 안의 줄바꿈은 공백으로 바꿨습니다.
2. 단어 토큰(정규식 `\w+|[^\w\s]`) 기준으로 80개를 넘으면 **맥락의 앞부분(가장 오래된 발화)부터** 잘랐습니다. 이렇게 해서 마지막 발화가 항상 남도록 했습니다.
   - 잘린 샘플 수: train 1,191개, test 106개
3. `Sarcasm_Explanation` 열은 제외했습니다. 이 열은 Non-Sarcasm 샘플에서 항상 비어 있어서, 넣으면 정답이 새어 나갑니다(데이터 누수).
4. 라벨은 원본 문자열(`Sarcasm`, `Non-Sarcasm`)을 그대로 썼습니다.

## 인용

```bibtex
@inproceedings{kim-etal-2024-kocosa,
  title     = {KoCoSa: Korean Context-aware Sarcasm Detection Dataset},
  author    = {Kim, Yumin and Suh, Heejae and Kim, Mingi and Won, Dongyeon and Lee, Hwanhee},
  booktitle = {Proceedings of the 2024 Joint International Conference on Computational Linguistics, Language Resources and Evaluation (LREC-COLING 2024)},
  year      = {2024},
  url       = {https://aclanthology.org/2024.lrec-main.864/}
}
```
