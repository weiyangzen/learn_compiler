# Research: sources/automake/lib/config.guess

## Purpose
Guesses the current host’s canonical system triplet or quadruplet by probing `uname`, libc/compiler behavior, and a large table of OS-specific cases.

## Important APIs/Data Structures
Top-level shell state includes `UNAME_MACHINE`, `UNAME_RELEASE`, `UNAME_SYSTEM`, `UNAME_VERSION`, `GUESS`, and the temp directory variables managed by `set_cc_for_build`. The script embeds large `case` tables over `uname` outputs plus a fallback generated C program for harder platforms.

## Control Flow
Startup handles `--help`, `--version`, and `--time-stamp`, validates argument count, initializes a cleanup trap, then captures uname facts. For Linux/GNU-family systems it may compile a preprocessed probe to distinguish libc families such as glibc, musl, uclibc, dietlibc, llvm libc, or Android. It next tries an extensive `case` table over uname combinations; if no match is found, it compiles and runs a fallback C program containing legacy platform probes. On total failure it prints a diagnostic bundle and suggests updating both `config.guess` and `config.sub`.

## Dependencies
Relies on Bourne shell, `uname`, `sed`, `grep`, `date`, `mktemp` or mkdir fallbacks, an optional C compiler (`CC_FOR_BUILD`, `HOST_CC`, or `CC`), and utilities like `ldd` and `hostinfo` on some platforms.

## Integration Points
Distributed as a standard GNU helper script under Automake’s `lib` directory and intended to be copied into generated packages or used by configure-time tooling. Its output is paired with `sources/automake/lib/config.sub`, which validates/canonicalizes configuration names.

## Risks
Correctness depends on a large evolving platform database and on the availability of probing tools. When no compiler is available, some guesses degrade to heuristics, especially on Linux libc detection. The script intentionally preserves compatibility with pre-POSIX `/bin/sh`, which constrains implementation style and makes maintenance more fragile.

## Test/Build Signals
Stable option outputs, explicit failure diagnostics, and the embedded age warning (`script_age`) are strong operational signals. The `timestamp='2025-07-10'` line records the helper’s specific upstream snapshot. The cleanup trap around temp directories is another sign the script is expected to run during real builds.
