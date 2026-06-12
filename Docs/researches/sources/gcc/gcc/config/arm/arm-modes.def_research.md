# Research: sources/gcc/gcc/config/arm/arm-modes.def

## Purpose
This file declares ARM-specific machine modes for GCC: FP16/BF16 scalar and vector modes, specialized condition-code modes, MVE predicate modes, fractional/accumulator vectors, opaque Neon aggregate integer modes, and tuple-like MVE structure modes.

## Important APIs/data structures
- `FLOAT_MODE`, `VECTOR_MODE`, `VECTOR_MODES`, `BOOL_MODE`, `VECTOR_BOOL_MODE`, `INT_MODE`, and `CC_MODE` entries define target-visible machine modes.
- `ADJUST_FLOAT_FORMAT` switches `HF` between IEEE and ARM alternative half-precision encodings and sets BF16 format explicitly.
- The `MVE_STRUCT_MODES` macro generates tuple/vector aggregate modes for 2- and 4-register MVE structures, then adjusts unit counts and alignment.
- The set of `CC_*` modes captures ARM-specific condition flag interpretations such as `CC_NZ`, `CC_RSB`, `CC_ADC`, and floating-point comparison modes.

## Control flow
There is no runtime control flow; this file is declarative input to GCC's mode-generation pipeline. The macros are expanded by GCC build tooling to create mode tables and helper accessors used throughout the backend.

## Dependencies
- Depends on target globals such as `arm_fp16_format`, `arm_half_format`, and `arm_bfloat_half_format`.
- Consumed by GCC's generated mode infrastructure and by ARM backend code that refers to the resulting mode names.

## Integration points
- Underpins RTL mode selection, register class behavior, vector typing, and builtin lowering across the ARM backend.
- MVE-specific builtins and patterns depend on predicate/vector modes like `V16BI`, `V8BI`, and the structure modes defined here.

## Risks
- Mode definitions are foundational; mistakes propagate into RTL typing, insn code generation, and ABI-sensitive layout.
- The conditional FP16 format adjustment must stay synchronized with target option semantics.
- Tuple-mode unit/alignment adjustments are easy to get wrong and would distort load/store lowering for MVE structure operations.

## Test/build signals
- Mode-generation failures show up during GCC build, often before ARM code compiles.
- ARM vector, FP16/BF16, and MVE regression suites are strong runtime/codegen signals.
- Unexpected mode mismatches typically appear as pattern selection failures or assertion trips in RTL expansion.
