# Research: sources/gcc/libgcc/config/aarch64/__arm_get_current_vg.S

## Purpose
This assembly routine exposes the current AArch64 vector granule (`VG`) in a streaming-compatible way for SME/SVE-aware runtime code.

## Important APIs/Data Structures
The only API is `__arm_get_current_vg`, marked with `variant_pcs`. It also reads the hidden data object `__aarch64_cpu_features`.

## Control Flow
The routine first checks `__aarch64_cpu_features` bit 30 to see whether SVE is available; if so it can immediately execute `cntd`. Otherwise it checks bit 42 for SME availability, verifies streaming mode by reading `SVCR`, and returns zero unless streaming mode is active. Success paths execute raw `cntd x0` and return the current vector granule in `x0`.

## Dependencies
It depends on macros from `aarch64-asm.h` and on `cpuinfo.c` populating `__aarch64_cpu_features` with the expected bit layout.

## Integration Points
This symbol is a low-level support routine for SME-capable code and complements the unwinder/value-unwind support that may need VG-related state.

## Risks
The file hardcodes feature-bit numbers in `__aarch64_cpu_features`, so it must stay synchronized with the CPU feature definition header. Incorrect gating would cause illegal-instruction faults on non-SVE/non-SME hardware.

## Test/Build Signals
Build success requires an assembler that accepts the raw `.inst` encodings and `variant_pcs` markup. Runtime signals are returning zero on unsupported/non-streaming states and a nonzero VG when SVE or streaming SME is active.
