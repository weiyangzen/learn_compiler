# Research: sources/gcc/config.guess

## Purpose
`config.guess` detects the host system and prints a canonical GNU system tuple. It is used during configure-time bootstrapping when the build host is not explicitly specified.

## Important APIs/data structures
Key shell variables are `timestamp`, `me`, `usage`, `version`, `help`, `tmp`, `dummy`, and the `UNAME_*` probes. The main helper is `set_cc_for_build()`, which creates a temporary directory, picks a build compiler, and enables compiler-assisted detection such as libc probing.

## Control flow
The script parses `--help`, `--version`, and `--time-stamp`, rejects extra arguments, installs a trap to remove its temp directory, and collects `uname` fields. It then performs layered detection: a special Linux/GNU branch probes libc flavor, and a very large `case` statement matches `UNAME_MACHINE:UNAME_SYSTEM:UNAME_RELEASE:UNAME_VERSION` to emit canonical tuples for many historical and modern systems. Some branches compile or preprocess helper snippets when kernel or ABI details cannot be inferred from `uname` alone. If no branch matches, the script reaches fallback diagnostics near the end.

## Dependencies
Dependencies are POSIX shell utilities, `uname`, `sed`, `grep`, `mktemp` or fallback temp-dir creation, and optionally a usable build compiler plus tools like `ldd` or `sysctl`.

## Integration points
Autoconf and top-level GCC configure logic call this script when canonical build or host names are needed. Its output feeds `config.sub`, configure case analysis, and downstream makefile conditionals.

## Risks
This script is intentionally huge and highly platform-specific, so stale platform knowledge is the main risk. Temporary-directory creation, compiler-assisted probing, and fallback heuristics can also fail on locked-down or unusual hosts.

## Test/build signals
Basic signals are correct `--help`/`--version` output and a plausible emitted triplet on known hosts. Build-system signals appear when configure chooses expected host-specific branches without requiring manual `--build` overrides.
