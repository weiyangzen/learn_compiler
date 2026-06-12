# Research: sources/gcc/libgcc/config/aarch64/__aarch64_have_sme.c

## Purpose
This file defines and initializes the hidden boolean gate `__aarch64_have_sme`, which other AArch64 `libgcc` routines use to decide whether SME-dependent code paths are safe at runtime.

## Important APIs/Data Structures
The key exported object is `__aarch64_have_sme` with hidden visibility and `nocommon` storage. Depending on platform configuration, the file also uses either `__getauxval(AT_HWCAP2)` or `__aarch64_sme_accessible()` to detect SME support.

## Control Flow
At compile time the file chooses one of four modes: constant true when building with `__ARM_FEATURE_SME`, constructor-based detection through `getauxval`, constructor-based detection through libc’s `__aarch64_sme_accessible`, or constant false. In the dynamic cases, a priority-90 constructor runs before ordinary user constructors and writes the result into `__aarch64_have_sme`.

## Dependencies
It depends on `auto-target.h`, libc feature availability, and optionally Linux `getauxval` conventions for `AT_HWCAP2` and `HWCAP2_SME`.

## Integration Points
Assembly helpers such as `__arm_sme_state`, `__arm_tpidr2_save`, and `__arm_za_disable` load this symbol directly before executing SME instructions.

## Risks
A wrong initialization order would make early constructor-time SME users mis-detect support. Platform feature macros also control which detection path is compiled, so misconfigured headers could freeze the symbol to the wrong constant value.

## Test/Build Signals
The build signal is the presence of the hidden symbol and, on Linux/libc-assisted builds, a constructor in the object. Runtime signals are correct enable/disable behavior of the dependent SME assembly helpers on systems with and without SME.
