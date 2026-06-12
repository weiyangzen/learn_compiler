# Research: sources/gcc/gcc/config/riscv/gnu.h

## Purpose
Defines GCC driver/linker specs for RISC-V GNU/Hurd targets.

## Important APIs/data structures
- `TARGET_OS_CPP_BUILTINS()`.
- `GNU_USER_DYNAMIC_LINKER` and `ICACHE_FLUSH_FUNC`.
- `CPP_SPEC`, `LD_EMUL_SUFFIX`, `LINK_SPEC`, `STARTFILE_PREFIX_SPEC`, and `RISCV_USE_CUSTOMISED_MULTI_LIB`.

## Control flow
This header contributes declarative spec strings that GCC expands when preprocessing and linking. The link spec chooses emulation suffixes from ABI, threads dynamic-linker selection through GNU user-space conventions, and handles static/static-pie cases.

## Dependencies
Depends on generic GNU-user helper macros plus shared RISC-V spec fragments like `XLEN_SPEC`, `ABI_SPEC`, and `DEFAULT_ENDIAN_SPEC`.

## Integration points
Selected for GNU/Hurd RISC-V targets, sitting between the generic backend and the OS-specific driver layer.

## Risks
As with other spec headers, most risk is in string-level command construction. ABI suffix logic and static/static-pie cases are easy to regress without obvious compile-time feedback.

## Test/build signals
Validation requires target-driver compile/link coverage. Typical failures are bad linker emulation names, wrong dynamic loader paths, or incorrect startup library search behavior.
