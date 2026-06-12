# Research: sources/gcc/gcc/cobol/dts.h

## Purpose
`dts.h` is a lightweight regex wrapper used in place of `std::regex` for this frontend. The comment explains the motivation directly: libstdc++ regex behavior in the target GCC version was too slow or effectively non-terminating for the COPY/CDF use case, so this header re-expresses the needed subset in terms of POSIX `regex(3)`.

## Important APIs/Data Structures
- `dts::csub_match` wraps `regmatch_t` and records `first`, `second`, `matched`, and `length()`.
- `dts::cmatch` is `std::vector<csub_match>`.
- `dts::regex` wraps `regex_t`, stores the original pattern, estimates subexpression count, and offers `size()`/`ready()`.
- `dts::regex_search` executes `regexec`, materializes `cmatch`, and optionally throws on invalid non-NUL-terminated input when exceptions are enabled.

## Control Flow
A caller constructs `dts::regex`, which compiles the pattern immediately and either throws or reports an error if compilation fails. `regex_search` validates the caller's `eoinput` convention, runs `regexec`, converts the POSIX match array into `csub_match` objects, and returns success/failure.

## Dependencies
The file depends on POSIX `<regex.h>`, standard containers and algorithms, and optionally on exception support. In non-exception builds it calls `cbl_errx` on compile errors, so it implicitly depends on frontend diagnostics being available.

## Integration Points
This wrapper is intended as a drop-in substitute for the subset of regex functionality needed by COPY replacement matching and related parsing helpers. It keeps that dependency local to the frontend instead of relying on problematic standard-library regex behavior.

## Risks
The wrapper intentionally diverges from `std::regex`: it only supports POSIX EREs, requires NUL-terminated input, and counts subexpressions by counting `'('`, which is a heuristic rather than a full parser. The comment also admits current behavior around `eoinput` is not semantically correct under exceptions-disabled GCC builds, so match boundary bugs are an acknowledged risk.

## Test/Build Signals
Good signals are COPY/REPLACING cases that previously stressed `std::regex`, plus explicit checks around capture counts, NUL-termination assumptions, and boundary-sensitive searches. Build success also verifies that POSIX regex APIs are available in the target toolchain.
