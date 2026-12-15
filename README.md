# Polish FastConformer transducer (int8) for sherpa-onnx

The release assets hold an ONNX export of NVIDIA [stt_pl_fastconformer_hybrid_large_pc](https://huggingface.co/nvidia/stt_pl_fastconformer_hybrid_large_pc) (transducer branch, int8 dynamic quantization) for [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) (`model_type = nemo_transducer`).

- Source model: NVIDIA, licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). This export changes the format and quantizes the weights. It does not retrain the model.
- Export: the sherpa-onnx script `scripts/nemo/fast-conformer-hybrid-transducer-ctc/export-onnx-transducer-non-streaming.py` with NeMo 3.0.0, then `onnxruntime.quantization.quantize_dynamic` (QUInt8).
- Files: `encoder.int8.onnx`, `decoder.int8.onnx`, `joiner.int8.onnx`, `tokens.txt`.
- Used by AURATAP as a Polish-only second pass.
