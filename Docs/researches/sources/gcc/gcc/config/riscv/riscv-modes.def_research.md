# Research: sources/gcc/gcc/config/riscv/riscv-modes.def

## Purpose
This file defines extra machine modes used by the RISC-V target, with heavy emphasis on vector mode families for RVV and fixed-length SIMD-style vectorization. It is the target’s mode inventory and sizing policy input to GCC’s mode generator.

## Important APIs/Data Structures
- Scalar additions:
  - `INT_MODE (OI, 32)`
  - `FLOAT_MODE (HF, 2, ieee_half_format)`
  - `FLOAT_MODE (TF, 16, ieee_quad_format)`
  - `FLOAT_MODE (BF, 2, 0)` plus `ADJUST_FLOAT_FORMAT`
- RVV mask modes via `VECTOR_BOOL_MODE (RVVM*BI, ...)`
- Whole-register RVV data modes via `RVV_WHOLE_MODES(LMUL)`
- Fractional LMUL RVV modes via `RVV_FRACT_MODE(...)`
- Tuple/segment modes via `RVV_NF8_MODES`, `RVV_NF4_MODES`, and `RVV_NF2_MODES`
- Fixed-length vector modes via `VLS_MODES(NBYTES)`
- Global constraints:
  - `MAX_BITSIZE_MODE_ANY_MODE`
  - `NUM_POLY_INT_COEFFS`

## Control Flow
The file is declarative, but its macro structure encodes a generation pipeline. Boolean mask modes are defined first and then post-adjusted for element count, alignment, precision, and bytesize. RVV data modes are generated systematically by LMUL and element type, then tuple modes are added for segment load/store forms. After the scalable families, the file defines fixed-length vector modes used for vectorization epilogues and bounded VLS operation. Each family relies on target-specific adjustment functions such as `riscv_v_adjust_nunits`.

## Dependencies
The file depends on GCC mode-generation macros and on target adjustment helpers named in the `ADJUST_*` calls. It also aligns with the vector policy enums and helpers declared in `riscv-opts.h` and `riscv-protos.h`.

## Integration Points
- Supplies the machine modes consumed by RVV code generation, vector builtins, and vectorization.
- Encodes both scalable RVV modes and fixed-length VLS modes in one place.
- Defines the poly-int coefficient count used for scalable vector sizing.

## Risks
This file is structurally dense. A wrong `ADJUST_NUNITS`, alignment, or mode family expansion would distort mode legality across the backend. The explicit comment about `GET_MODE_SIZE` overflow explains a hard current limit: the maximum vector length is artificially capped by wider GCC infrastructure, not by the RISC-V ISA itself.

## Test/Build Signals
There are no standalone tests here, but many downstream failures trace back to mode definition mistakes: mode generator errors, invalid vector legalization, wrong auto-vectorization choices, or selftest failures in `riscv-selftests.cc` that exercise poly-int and related mode computations.
