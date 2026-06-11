## `sources/llvm-project/llvm/lib/Analysis/VectorUtils.cpp`
- Purpose: central LLVM vectorization utility implementation for intrinsic classification, shuffle-mask analysis/transforms, scalar/vector element reasoning, metadata propagation, bitwidth shrinking, and interleaved memory-access grouping.
- Important symbols: `isTriviallyVectorizable`, `isVectorIntrinsicWithScalarOpAtArg`, `isVectorIntrinsicWithOverloadTypeAtArg`, `findScalarElement`, `getSplatValue`, `isSplatValue`, shuffle helpers such as `widenShuffleMaskElts`/`scaleShuffleMaskElts`, `computeMinimumValueSizes`, metadata helpers `uniteAccessGroups`/`propagateMetadata`, and `InterleavedAccessInfo::{collectConstStrideAccesses, analyzeInterleaving, invalidateGroupsRequiringScalarEpilogue}`.
- Configuration and policy: `MaxInterleaveGroupFactor` is a hidden `cl::opt` limiting interleave factor; many routines hard-code intrinsic IDs and metadata kinds, so behavior is table/switch driven rather than inferred.
- Dependencies: deep coupling to LLVM IR and analysis layers (`DemandedBits`, `LoopInfo`, `ScalarEvolution`, `TargetTransformInfo`, pattern matching, memory metadata APIs); interleaving logic depends on pointer-stride/SCEV reasoning and dependence collection done elsewhere.
- Integration role: supplies reusable legality/canonicalization logic for loop and SLP vectorizers, especially around when scalar IR can be widened, how shuffles can be normalized/rescaled, how vectorized instructions keep safe metadata, and when strided loads/stores can become interleaved groups.
- Risks: large switch lists for intrinsics are easy to get out of sync with new LLVM intrinsics; many helpers assume fixed-width vectors or bounded recursion; `computeMinimumValueSizes` intentionally bails out on several IR shapes; interleaving legality is sensitive to dependence, wraparound, predication, and scalar-epilogue constraints.
- Study notes: read in clusters rather than top-to-bottom: intrinsic-shape predicates, scalar/splat extraction, shuffle algebra, demanded-bits shrink analysis, metadata merging, then interleaved-access analysis; the interleaving code comments document the intended code-motion safety model and are as important as the implementation.

## `sources/llvm-project/llvm/lib/Analysis/models/gen-inline-oz-test-model.py`
- Purpose: generates a mock TensorFlow SavedModel for LLVM inlining tests; the model is a thin `tf.function` that always returns a constant inlining decision.
- Important symbols: `POLICY_DECISION_LABEL = "inlining_decision"`, `POLICY_OUTPUT_SPEC`, `get_input_signature()` listing scalar int64/float32/int32 features, `build_mock_model()`, and `main()` where optional `"never"` flips advice from `1` to `0`.
- Dependencies: TensorFlow SavedModel APIs, filesystem writes via `os.path.join`, and LLVM-side consumers expecting both the SavedModel signature name `"action"` and a sidecar `output_spec.json`.
- Integration role: test fixture generator for MLGO inline-optimizer paths; it matches the expected feature names and output schema without needing a real neural model.
- Risks: the feature list is hard-coded and must track LLVM’s inliner feature schema exactly; asserts are the only CLI validation; `importlib.util` is imported but unused.
- Study notes: the real contract is the combination of `TensorSpec` names/dtypes plus `output_spec.json`; the model body itself is intentionally trivial.

## `sources/llvm-project/llvm/lib/Analysis/models/gen-regalloc-eviction-test-model.py`
- Purpose: builds a mock SavedModel for register-allocation eviction tests that always selects the first evictable live range.
- Important symbols: `POLICY_DECISION_LABEL = "index_to_evict"`, `PER_REGISTER_FEATURE_LIST = ["mask"]`, `NUM_REGISTERS = 33`, `get_input_signature()` returning a dict of vector specs, and `build_mock_model()` using `argmax(mask)`.
- Dependencies: TensorFlow, SavedModel export, and LLVM’s ML regalloc test harness expecting the `"action"` signature and `output_spec.json`.
- Integration role: emulates the eviction-policy ABI, especially the per-register mask input and scalar int64 output, for deterministic tests.
- Risks: `NUM_REGISTERS` is fixed in the script; schema drift would silently invalidate tests; the dummy `module.var` exists only to satisfy TF C API expectations, so removing it may break downstream loading.
- Study notes: unlike the inline model, this model’s signature is a dictionary input, which matters for any consumer reproducing the same SavedModel call convention.

## `sources/llvm-project/llvm/lib/Analysis/models/gen-regalloc-priority-test-model.py`
- Purpose: generates a mock SavedModel for register-allocation priority tests; output is a float priority computed as a sum of visible features.
- Important symbols: `POLICY_DECISION_LABEL = "priority"`, per-live-interval feature lists (`li_size`, `stage`, `weight`), context features (`discount`, `reward`, `step_type`), and `build_mock_model()` which casts/sums all features and adds `module.var`.
- Dependencies: TensorFlow SavedModel APIs and LLVM ML regalloc consumers that expect a scalar float output plus matching `output_spec.json`.
- Integration role: deterministic priority-policy stub that exercises the input/output ABI more realistically than a pure constant because it reads every provided feature.
- Risks: comments are slightly inconsistent with behavior; all interface validation is via asserts; as with the eviction model, the dummy TF variable is part of the loading workaround.
- Study notes: this script is useful for understanding the expected regalloc-priority feature surface because it explicitly partitions live-interval features from generic RL context features.

## `sources/llvm-project/llvm/lib/Analysis/models/interactive_host.py`
- Purpose: FIFO-based interactive host for testing LLVM’s `InteractiveModelRunner`; it launches the compiler, reads streamed observations, prints features, and sends advice back synchronously.
- Important symbols: `send()` serializes scalar advice according to a `log_reader.TensorSpec`; `run_interactive()` creates `<root>.in`/`<root>.out` FIFOs, spawns the compiler, uses `log_reader.read_header` and `read_one_observation`, and calls a user callback `make_response`.
- Dependencies: local `log_reader`, `ctypes` for binary layout, `subprocess.Popen`, named pipes via `os.mkfifo`, and the compiler-side protocol matching the same rootname.
- Integration role: reusable test harness for pass-specific interactive ML tests, bridging textual event headers and binary tensor payloads.
- Risks: `send()` currently asserts `int64` advice only despite a `Union[int, float]` API; cleanup unconditionally calls `os.unlink`, so partial setup failures could raise in `finally`; stdout from the compiler is discarded and stderr is buffered until process end.
- Study notes: the protocol is mixed-mode I/O: JSON lines for event framing plus raw tensor bytes; understanding `log_reader.py` is necessary to interpret the stream correctly.

## `sources/llvm-project/llvm/lib/Analysis/models/log_reader.py`
- Purpose: parser for LLVM training logs as emitted by `TrainingLogger.cpp`, converting JSON-framed metadata plus binary tensor payloads into Python objects.
- Important symbols: `_element_types` string-to-`ctypes` map, `TensorSpec.from_dict()`, `TensorValue` with random access over a ctypes view, `read_header()`, `read_one_observation()`, `read_stream()`, and `pretty_print_tensor_value()`.
- Dependencies: `ctypes`, `json`, `math.prod`, buffered binary I/O, and a precise external log format defined in LLVM C++ code.
- Integration role: shared low-level protocol reader used by interactive tooling and standalone log inspection; it defines the practical ABI between LLVM-generated logs and Python-side consumers.
- Risks: `read_tensor()` does not verify short reads; `TensorValue` assumes the buffer is valid for the full tensor size; `from_dict()` has a typo in the error message (`"uknown"`); format errors mostly fail through asserts/exceptions rather than recovery.
- Study notes: observations may be preceded by a `"context"` event and may optionally include a score block; the separator `f.readline()` calls after tensor reads imply the binary format includes newline delimiters between payload sections.

## `sources/llvm-project/llvm/lib/Analysis/models/saved-model-to-tflite.py`
- Purpose: converts an MLGO TensorFlow SavedModel directory into a TFLite model directory and copies `output_spec.json` alongside the converted model.
- Important symbols: `main(argv)`, `tf.lite.TFLiteConverter.from_saved_model(sm_dir)`, `converter.target_spec.supported_ops = [tf.lite.OpsSet.TFLITE_BUILTINS]`, and output naming `model.tflite`.
- Dependencies: TensorFlow Lite conversion APIs, filesystem helpers in `tf.io.gfile`, and an existing SavedModel exported in the ABI expected by LLVM MLGO.
- Integration role: build/packaging utility for deploying test or production models to environments that consume TFLite instead of SavedModel.
- Risks: conversion options are minimal and may fail on unsupported ops; `greedy_policy` is imported but unused; only `output_spec.json` is preserved, so any other sidecar metadata would be dropped.
- Study notes: this script is format conversion only; it does not inspect or validate model semantics beyond successful TFLite conversion.

## `sources/llvm-project/llvm/lib/Analysis/models/seedEmbeddingVocab75D.json`
- Purpose: static seed vocabulary of learned-looking embeddings for ML analysis; visible top-level groups are `"Opcodes"`, `"Types"`, and `"Arguments"`.
- Important symbols/configuration: each token maps to a fixed-length numeric vector; the filename indicates 75-dimensional embeddings, and the visible entries are consistent with dense float arrays for LLVM IR concepts like `Add`, `Load`, `VectorTy`, and `Constant`.
- Dependencies: data-only artifact, but its schema clearly assumes a consumer that indexes by exact token strings and expects consistent embedding width across all categories.
- Integration role: likely bootstraps or featurizes LLVM IR entities for an ML pipeline by providing stable initial embeddings for opcode/type/argument classes.
- Risks: schema is implicit rather than self-describing beyond key names and filename; manual edits can easily break dimensional consistency; token coverage is closed-world and will stale as IR vocabulary evolves.
- Study notes: treat this as ABI-relevant model data rather than casual configuration: exact keys, category names, and vector lengths are the important contract, not the individual float values.
