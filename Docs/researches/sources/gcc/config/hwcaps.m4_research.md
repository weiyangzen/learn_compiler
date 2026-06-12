# Research: sources/gcc/config/hwcaps.m4

## Purpose
`hwcaps.m4` detects Solaris-specific assembler and linker options that suppress hardware capability tagging, then exports corresponding compile and link flags.

## Important APIs/Data Structures
The macros are `GCC_CHECK_ASSEMBLER_HWCAP` and `GCC_CHECK_LINKER_HWCAP`. They manage `HWCAP_CFLAGS`, `HWCAP_LDFLAGS`, probe booleans `ac_hwcap_flags` and `ac_hwcap_ldflags`, and an Automake conditional `HAVE_HWCAP`.

## Control Flow
The assembler check first canonicalizes the target and only probes `solaris2*` targets. It appends `-Wa,-nH` to `CFLAGS`, attempts a compile, and prefixes `HWCAP_CFLAGS` on success. The linker check requires `AC_PROG_LD`, injects `-mclear-hwcap` into `LDFLAGS`, attempts a link, exports `HWCAP_LDFLAGS` on success, and defines `HAVE_HWCAP` when the probe is not `no`.

## Dependencies
The file depends on Autoconf canonical triplets, a usable linker probe, and Solaris toolchain semantics. The link test also assumes `AC_TRY_LINK` is adequate to validate the linker flag.

## Integration Points
Consumers can append the substituted HWCAP flags to target-specific build rules and gate Makefile fragments with `HAVE_HWCAP`. This lets GCC avoid emitting unsupported hardware-capability metadata on Solaris.

## Risks
The linker branch assigns `LDFLAGS="$LFLAGS -mclear-hwcap"`, which makes the test sensitive to the surrounding `LFLAGS` variable name rather than the saved `LDFLAGS`. More broadly, the Solaris-only assumptions mean similarly named flags on other systems are intentionally ignored to avoid miscompilation.

## Test/Build Signals
Configure prints `checking for as that supports -Wa,-nH` and `checking for -mclear-hwcap`. Positive results populate `HWCAP_CFLAGS` and `HWCAP_LDFLAGS`; failures leave them empty and may disable `HAVE_HWCAP`.
