# Research: sources/gcc/libgcc/config/riscv/sfp-machine.h

## Purpose
This header configures GCC soft-fp for RISC-V across RV32 and RV64, including word geometry, multiply/divide kernels, NaN policy, rounding-mode acquisition, and exception publication to `fflags`.

## Important APIs/Data Structures
- RV32/RV64-specific `_FP_W_TYPE*`, `_FP_MUL_MEAT_*`, `_FP_DIV_MEAT_*`, `_FP_NANFRAC_*`.
- `TItype`/`UTItype` declarations on RV64.
- `CMPtype` typedef matching `__libgcc_cmp_return__`.
- Rounding/exception constants: `FP_RND_*`, `FP_EX_*`.
- Exception/rounding hooks: `_FP_DECL_EX`, `FP_INIT_ROUNDMODE`, `FP_HANDLE_EXCEPTIONS`.
- Endianness and `strong_alias` definitions.

## Control Flow
- Compile-time split chooses 32-bit or 64-bit internal soft-fp word organization.
- If hardware FP or Zfinx is present, `FP_INIT_ROUNDMODE` reads the rounding mode with `frrm`, and `FP_HANDLE_EXCEPTIONS` writes pending exception bits to `fflags`.
- Otherwise, it defaults rounding to nearest and leaves exception handling inert.
- `_FP_CHOOSENAN` always returns a canonical quiet NaN rather than propagating payloads.

## Dependencies
- Depends on the generic soft-fp framework and, optionally, hardware CSRs `frrm`/`fflags`.
- Conditional on `__riscv_flen` or `__riscv_zfinx`.

## Integration Points
- Central machine header for RISC-V soft-fp source files.
- Couples soft-fp emulation to the architectural FP status model when present.

## Risks
- Canonical-NaN policy differs from payload-preserving targets and affects observable behavior.
- CSR-based exception publishing only happens when hardware FP/Zfinx macros are defined.
- Word-geometry mistakes would corrupt all multiword soft-fp operations.

## Test/Build Signals
- Validation should include RV32/RV64 soft-fp arithmetic, rounding-mode sensitivity, canonical NaN behavior, and `fflags` updates when hardware status registers are available.
