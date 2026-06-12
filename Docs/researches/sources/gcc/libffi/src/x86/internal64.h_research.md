# Research: sources/gcc/libffi/src/x86/internal64.h

## Purpose
This internal header defines return encodings, flag bits, and static-trampoline sizing for the x86-64 SysV backend. It is the shared contract between `x86/ffi64.c` and `x86/unix64.S`.

## Important APIs/data structures
- Return kind constants: `UNIX64_RET_VOID`, integer forms, `UNIX64_RET_XMM32`, `UNIX64_RET_XMM64`, x87 forms, and mixed register/structure return forms such as `UNIX64_RET_ST_XMM0_RAX`.
- Feature flags: `UNIX64_FLAG_RET_IN_MEM` and `UNIX64_FLAG_XMM_ARGS`.
- Size packing constant: `UNIX64_SIZE_SHIFT`.
- Static trampoline constants: `UNIX64_TRAMP_MAP_SHIFT`, `UNIX64_TRAMP_MAP_SIZE`, and `UNIX64_TRAMP_SIZE`.

## Control flow
There is no runtime code here. The macros define how `ffi64.c` communicates result reconstruction and argument-register state to `unix64.S`.

## Dependencies
- Included by `x86/ffi64.c` and `x86/unix64.S`.
- Depends on `ENDBR_PRESENT` when CET is enabled, because that changes static trampoline stride.

## Integration points
`ffi_prep_cif_machdep` in `ffi64.c` packs return-type and structure-size information into this encoding, and `unix64.S` decodes it through a jump table after the callee returns. The static trampoline constants also feed the generic trampoline manager through `ffi_tramp_arch`.

## Risks
This file is ABI glue. A single wrong numeric value would misroute result handling between `%rax`, `%rdx`, `%xmm0`, `%xmm1`, or indirect memory. The packed size field is another coupling point because assembly uses it for `rep movsb` when reconstructing small struct returns.

## Test/build signals
The main signals are successful SysV x86-64 call/closure tests and correct static trampoline behavior on CET and non-CET configurations. Misconfigurations here usually show up as wrong return values rather than outright crashes, so coverage of mixed aggregate returns matters.
