# Research: sources/gcc/gcc/config/rs6000/option-defaults.h

## Purpose
This header centralizes compile-time default option specs for rs6000 targets. It translates configure-time defaults such as `--with-cpu`, `--with-tune`, `--with-float`, and ABI defaults into GCC driver spec fragments that only apply when the user did not override them.

## Important APIs/data structures
- Selects option spellings `OPT_64`/`OPT_32` based on whether the OS is AIX (`maix64`/`maix32`) or non-AIX (`m64`/`m32`).
- Derives `OPT_ARCH64` and `OPT_ARCH32` from `TARGET_DEFAULT & OPTION_MASK_64BIT`.
- Exports `OPTION_DEFAULT_SPECS`, a spec table with entries for `abi`, `tune`, `tune_32`, `tune_64`, `cpu`, `cpu_32`, `cpu_64`, and `float`.
- Provides a fallback `#define OPTION_GLIBC 0` for non-Linux targets because `rs6000.md` references it unconditionally.

## Control flow
Behavior is driven by preprocessor branches:
- AIX vs non-AIX changes the option names used in generated specs.
- Presence or absence of 64-bit defaults changes which spec fragments are guarded by `m32` or `m64`.
At GCC driver runtime, `OPTION_DEFAULT_SPECS` only injects defaults when explicit user options are absent.

## Dependencies
- Depends on target macros such as `TARGET_AIX_OS`, `TARGET_DEFAULT`, and `OPTION_MASK_64BIT`.
- Intended to be included after headers that may redefine `TARGET_DEFAULT`.

## Integration points
- Consumed by GCC's spec machinery for rs6000 command-line option synthesis.
- Keeps machine description code (`rs6000.md`) buildable across Linux and non-Linux targets through the `OPTION_GLIBC` fallback.

## Risks
- Inclusion order matters; the file explicitly requires later inclusion after headers that affect `TARGET_DEFAULT`.
- Spec-fragment errors here can silently apply the wrong default CPU/tune/ABI across a whole toolchain build.
- The unconditional `OPTION_GLIBC` fallback hides missing Linux-specific definitions by design; that is useful but can also mask configuration mistakes.

## Test/build signals
- Driver tests should verify that defaults appear only when the corresponding user options are absent.
- AIX vs non-AIX option spelling is a key configuration signal.
- Bootstrap or `.md` compilation failures involving `OPTION_GLIBC` would implicate this header quickly.
