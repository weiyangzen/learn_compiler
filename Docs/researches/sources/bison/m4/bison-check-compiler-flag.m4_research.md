# Research: sources/bison/m4/bison-check-compiler-flag.m4

## Purpose
This Autoconf macro tests whether the active language compiler accepts a candidate flag by attempting a full link, not just compilation. Its purpose is to avoid false positives for flags that compile but fail during link or runtime setup.

## Important APIs/Data Structures
The exported interface is `BISON_CHECK_COMPILER_FLAG(FLAG, [ACTION-SUCCESS], [ACTION-FAILURE], [EXTRA-FLAGS])`. Internally it uses `AS_VAR_PUSHDEF`, `AC_CACHE_CHECK`, temporary save/restore of `_AC_LANG_PREFIX[]FLAGS`, and `AC_LINK_IFELSE` around an optional probe body.

## Control Flow
When invoked, the macro computes a cache variable name keyed by language, extra flags, and the tested flag, temporarily appends the candidate flag to the current compiler flags, runs a link test, stores `yes` or `no` in the cache, restores the original flags, and then executes the caller-supplied success or failure action.

## Dependencies
It depends on Autoconf primitives such as `AC_PREREQ`, `_AC_LANG_PREFIX`, `AC_LANG_PROGRAM`, `AC_LINK_IFELSE`, and shell-variable helpers. The optional fifth argument lets callers provide a richer test body than the default empty program.

## Integration Points
This macro integrates with `bison-cxx-std.m4`, which uses it to probe supported C++ standard flags, and with `configure.ac` logic that needs reliable flag detection. It is a low-level configure-time utility, not a runtime component.

## Risks
The main risk is cache-key correctness and probe adequacy: if the cache key omits relevant context or the probe body is too weak, configure may reuse a stale answer or accept a partially working flag. The deliberate choice to link rather than merely compile is the mitigation for that class of bug.

## Test/Build Signals
Signals are configure-time cache entries and `checking whether ... compiler accepts ...` messages. Successful callers generally respond by `AC_SUBST`-ing a flag variable when this macro reports success.
