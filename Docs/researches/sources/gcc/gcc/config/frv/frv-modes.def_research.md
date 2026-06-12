# Research: sources/gcc/gcc/config/frv/frv-modes.def

## Purpose
Declares FR-V-specific condition-code and vector machine modes for GCC's mode generator.

## Important APIs/Data Structures
- Custom CC modes: `CC_UNS`, `CC_NZ`, `CC_FP`, `CC_CCR`.
- Vector modes: `V4QI` and `V4SI`.
- The file comments document intended semantics for each CC mode class.

## Control Flow
Declarative only. GCC's mode-generation step reads this file to build mode enums and metadata used later by compare selection, instruction predicates, and vector codegen.

## Dependencies
- Consumed by `genmodes`.
- Must remain synchronized with FR-V machine descriptions and helpers such as `frv_select_cc_mode`.

## Integration Points
- Used by generated headers and the FR-V backend for compare/result mode interpretation.
- Vector mode availability influences vector operations and operand typing.

## Risks
- CC-mode mismatches with machine-description patterns can break conditional execution or comparisons.
- Vector-mode changes alter generated enums and may cascade into backend assumptions.

## Test/Build Signals
- Signals include successful mode generation and FR-V backend compilation.
- Regression coverage should include signed/unsigned/FP comparisons and vector-operand codegen tests.
