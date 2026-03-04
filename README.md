# RAG Chunk Size Evaluation with LlamaIndex & Gemini

## 概要 (Overview)
このプロジェクトは、RAG（Retrieval-Augmented Generation）システムにおける「チャンクサイズ」の違いが、LLMの回答精度にどのような因果的影響を与えるかを検証した実験です。
LlamaIndexとGemini APIを使用し、実際のPDFドキュメントを読み込ませたうえで、「文字の類似度」と「LLM-as-a-Judge」の2つのアプローチで回答の精度を評価しました。

## 使用している技術 (Tech Stack)
* Python
* LlamaIndex
* Google Gemini API (`gemini-2.5-flash`, `gemini-2.5-pro`)
* Gemini Embeddings (`gemini-embedding-001`)
* Pandas

## ファイル構成 (Files)
* `RAG_pra (1).ipynb`: RAGの構築、インデックス化、クエリエンジンの実行、および精度評価（LLM-as-a-Judge）を行うメインのJupyter Notebookです。
* `Religion_lifesatisfied_analysis .pdf`: 今回のRAG検証のソースとして使用した分析レポート（ダミー/サンプルデータ）です。

## 実験結果のハイライト (Key Findings)
PDF資料（世界価値観調査を用いた神の重要度と生活満足度の分析）をベースに以下の検証を行いました。

1. **大チャンク (1024文字) vs 小チャンク (256文字)** の比較実験を実施。
2. **文字の類似度による評価**: チャンクサイズを256に小さくすることで、模範解答との類似度が平均3ポイント（+6%）向上しました。余分なノイズが減り、ピンポイントな回答が生成されたと考えられます。
3. **LLM-as-a-Judgeによる意味的評価**: 一方で、意味的な合致度をLLMに採点させた結果、小チャンク（256文字）では平均スコアが大幅に低下（-22.1%）しました。これは、文脈が分断され、前提条件と結論が別のチャンクに分かれてしまったことで、不完全な情報抽出が起きたためと推測されます。

