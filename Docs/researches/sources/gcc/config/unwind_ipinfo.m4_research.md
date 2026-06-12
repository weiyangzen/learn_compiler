# Research: sources/gcc/config/unwind_ipinfo.m4

## Purpose
This file determines whether `_Unwind_GetIPInfo` should be considered available, without performing a direct link test. The macro is designed for build contexts such as `libstdc++-v3` and `libjava` where reliable automatic probing is difficult or impossible.

## Important APIs/Data Structures
The file exports `GCC_CHECK_UNWIND_GETIPINFO`.
It consumes the `--with-system-libunwind` option through `AC_ARG_WITH`.
Decision state is stored in shell variables `with_system_libunwind` and `have_unwind_getipinfo`.
If support is considered present, the macro defines `HAVE_GETIPINFO`.

## Control Flow
The macro begins by parsing `--with-system-libunwind`. If the user did not specify a value, it assigns a target-based default: HP-UX on IA-64 defaults to `yes`, all other targets default to `no`.
It then derives `have_unwind_getipinfo` from two branches. When using a system libunwind, IA-64 targets are forced to `no` and all others to `yes`. When not using system libunwind, the decision is based on Darwin version matching, with Darwin 3 through 8 marked unsupported and everything else marked supported.
The Darwin pattern uses `changequote` to make bracket-heavy shell patterns easier to express inside M4 source. If the final result is `yes`, `HAVE_GETIPINFO` is defined.

## Dependencies
This macro depends on `AC_DEFUN`, `AC_ARG_WITH`, and `AC_DEFINE`.
Its logic depends on the `target` triplet already being available in the surrounding configure environment.
There is no compile, link, or run test; the dependency is purely on curated target knowledge encoded in shell pattern matches.

## Integration Points
The resulting `HAVE_GETIPINFO` symbol is intended for runtime libraries or exception/unwind consumers that need to know whether `_Unwind_GetIPInfo` can be used.
The `--with-system-libunwind` option gives packagers and platform maintainers a way to steer the decision toward installed libunwind behavior instead of GCC’s internal assumptions.
Because the macro intentionally avoids active probing, it acts as a policy table embedded into the configure layer.

## Risks
This file trades detection accuracy for portability and configurability. Any target behavior change that is not reflected in the hard-coded pattern rules will produce stale results.
The target heuristics are asymmetric and selective: only a few Darwin and IA-64 cases receive special handling, so obscure platforms may be classified optimistically.
Because there is no link test, configure cannot catch mismatches between headers, unwind runtime, and actual symbol availability on the current system.

## Test/Build Signals
The main build signal is whether `HAVE_GETIPINFO` appears in generated configuration output.
Secondary signals come from the resolved values of `with_system_libunwind` and `have_unwind_getipinfo` during configure logging.
The absence of compile/link probes is itself a signal: support is inferred from target policy rather than empirically tested.
