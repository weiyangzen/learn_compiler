# Research: sources/gcc/gcc/config/riscv/thead-vector-builtins-functions.def

## Purpose
This definition table declares T-Head vector builtin families for the generator framework. It focuses on XTheadVector load/store forms and a vector extract operation.

## Important APIs/Data Structures
- `DEF_RVV_FUNCTION(NAME, SHAPE, PREDS, OPS_INFO)` entries under `REQUIRED_EXTENSIONS XTHEADVECTOR_EXT`.
- Builtin families are grouped by addressing style:
  - basic load/store width forms: `vlb`, `vlh`, `vlw`, `vlbu`, `vlhu`, `vlwu`, `vsb`, `vsh`, `vsw`
  - strided forms: `vls*`, `vss*`
  - indexed forms: `vlx*`, `vsx*`, `vsux*`
  - extract form: `vext_x_v`
- Shape names such as `th_loadstore_width`, `th_indexed_loadstore_width`, and `th_extract` encode backend lowering strategy.

## Control Flow
- Like other `.def` files, this is declarative rather than executable.
- The generator includes the file with an active `DEF_RVV_FUNCTION` definition and creates metadata/registry artifacts from the rows.
- `REQUIRED_EXTENSIONS` gates the whole table to `XTHEADVECTOR_EXT`.

## Dependencies
- Depends on T-Head-specific shape and operand-signature definitions elsewhere in the RISC-V vector builtin framework.
- Tied to the public pragma/header path in `riscv_th_vector.h` and to T-Head backend support in `thead.cc`.

## Integration Points
- Feeds intrinsic registration and public API generation for T-Head vector operations.
- Extension gating here must align with target feature detection and the pragma-based T-Head intrinsic enablement.

## Risks
- Because many names are width/addressing variants, omissions or signature mismatches can leave holes that are easy to miss without matrix-style tests.
- A mismatch between declared shapes and backend lowering support would likely fail during registration or code generation rather than in this file alone.

## Test/Build Signals
- T-Head vector intrinsic availability tests under `-march` configurations with `xtheadvector` are the key signal.
- Compile/codegen tests for each addressing family validate that the declarative table, shape logic, and backend lowering agree.
