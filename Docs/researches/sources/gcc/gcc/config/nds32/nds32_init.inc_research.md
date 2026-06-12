# Research: sources/gcc/gcc/config/nds32/nds32_init.inc

## Purpose
`nds32_init.inc` is a startup assembly include that defines the `nds32_init` macro used to initialize essential runtime machine state on NDS32 systems before normal execution proceeds. Its job is minimal but critical: set up the global pointer, optionally configure EX9 instruction-table support, optionally enable the floating-point unit and denormal flush-to-zero behavior, and initialize the stack pointer.

## Important APIs/data structures
- `.macro nds32_init` / `.endm`: the single exported interface in this file.
- Linker/runtime symbols consumed by the macro:
  - `_SDA_BASE_` for small-data/global-pointer initialization
  - `_ITB_BASE_` for EX9 instruction table base setup
  - `_stack` for initial stack pointer value
- Architectural/system registers referenced:
  - `$MSC_CFG` to detect EX9 hardware presence
  - `$ITB` to publish the EX9 instruction table base
  - `$FUCOP_CTL` to enable the FPU
- Floating-point control/status flow uses `fmfcsr` and `fmtcsr` to set flush-to-zero mode.
- Scratch registers used during setup are `$r0`, `$r1`, and `$r2`; destination architectural state includes `$gp` and `$sp`.

## Control flow
- The macro always starts by loading `_SDA_BASE_` into `$gp`, establishing the global-pointer base used for data access.
- If `__NDS32_EXT_EX9__` is defined at assembly time, the macro reads `$MSC_CFG`, masks bit 24, and conditionally branches around EX9 setup if the hardware feature is absent.
- When EX9 hardware is detected, the macro loads `_ITB_BASE_` and writes it to `$ITB`, establishing the instruction table base expected by EX9 support.
- If either `__NDS32_EXT_FPU_DP__` or `__NDS32_EXT_FPU_SP__` is defined, the macro enables the FPU by setting bit 0 in `$FUCOP_CTL`, issues `dsb`, then sets bit `0x1000` in the floating-point CSR to enable denormalized flush-to-zero mode, followed by another `dsb`.
- The macro always ends by loading `_stack` into `$sp`, establishing the initial default stack pointer.

## Dependencies
- NDS32 assembler macro support and instruction set, including `la`, `mfsr`, `mtsr`, `mtusr`, `fmfcsr`, `fmtcsr`, `ori`, `and`, `beqz`, and `dsb`.
- Compile-time feature macros supplied by the build/startup environment:
  - `__NDS32_EXT_EX9__`
  - `__NDS32_EXT_FPU_DP__`
  - `__NDS32_EXT_FPU_SP__`
- Linker script or runtime environment must provide valid definitions for `_SDA_BASE_`, `_ITB_BASE_`, and `_stack`.
- Hardware register semantics for `$MSC_CFG`, `$ITB`, and `$FUCOP_CTL` must match the assumptions embedded in the bit tests and writes.

## Integration points
- This file is intended to be included by low-level startup assembly, CRT code, boot code, or BSP code that needs a standard NDS32 initialization sequence.
- It integrates with small-data code generation by establishing `$gp` against `_SDA_BASE_`, which must match how the compiler and linker expect SDA accesses to work.
- It integrates with optional EX9 support by publishing `_ITB_BASE_` only when both the assembler configuration and runtime hardware detection permit it.
- It integrates with compiler-generated floating-point code by enabling the FPU before any FPU instruction stream executes.
- It integrates with the broader runtime environment through the initial `_stack` symbol and any linker script that places those symbols.

## Risks
- The macro assumes the linker symbols are valid very early in startup. If `_SDA_BASE_`, `_ITB_BASE_`, or `_stack` are missing or misplaced, initialization fails immediately.
- EX9 setup is guarded both by compile-time and runtime checks. If either side is wrong, the instruction-table base may be omitted when needed or programmed on unsupported hardware.
- FPU enablement assumes it is safe to touch `$FUCOP_CTL` and floating-point CSR during startup. On systems with privilege restrictions or alternate boot sequencing, this may fault or conflict with firmware expectations.
- Scratch register usage is hard-coded. Callers must ensure the macro runs in a context where clobbering `$r0`-`$r2` is acceptable.
- Flush-to-zero mode is enabled unconditionally whenever FPU support is compiled in. That changes floating-point behavior and may be surprising if another runtime component expects different denormal handling.

## Test/build signals
- Build success requires the assembler to accept the macro syntax, conditional assembly guards, register names, and special-register mnemonics used here.
- Integration validation should confirm startup objects resolve `_SDA_BASE_`, `_ITB_BASE_`, and `_stack` without linker errors.
- Hardware/runtime validation signals include:
  - `$gp` pointing at the expected small-data base after reset/startup
  - `$sp` loaded with the intended initial stack
  - EX9 systems observing `$ITB` programmed only when supported
  - FPU-enabled systems able to execute floating-point instructions after startup without illegal-instruction faults
- Failures will usually surface at boot or first-use time rather than during normal compilation, so board-level or simulator startup tests are the relevant verification path.
