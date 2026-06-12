# Research: sources/gcc/gcc/go/gospec.cc

## Purpose
`gospec.cc` implements Go-specific GCC driver behavior. It inspects decoded command-line options and rewrites the effective driver invocation so Go compilation/linking uses the right frontend, output handling, libraries, split-stack flags, debug defaults, and link ordering.

## Important APIs/data structures
- `lang_specific_driver` is the main driver hook.
- `lang_specific_pre_link` and `lang_specific_extra_outfiles` satisfy the GCC language-driver interface.
- The file uses bit flags (`LANGSPEC`, `MATHLIB`, `THREADLIB`, `WITHLIBC`, `SKIPOPT`) to tag decoded options while scanning.
- Core GCC driver structures are `cl_decoded_option` arrays plus helper APIs like `generate_option`.
- Constants such as `LIBGO`, `LIBGOBEGIN`, `THREAD_LIBRARY`, and math-library macros define injected link dependencies.

## Control flow
- `lang_specific_driver` scans the decoded option array once to infer whether libgo is required, whether linking will happen, whether static linking/split stack/profile/debug options are active, and whether special libraries or output naming have already been specified.
- It records the first `.go` input to support forced `-o` insertion, because without an output file the GCC driver would invoke `go1` separately per input.
- It allocates a new decoded-option vector sized for the original args plus injected options/libraries.
- During reconstruction it:
  copies the original program arg,
  conditionally adds `-fsplit-stack`,
  forces `-g1` when no debug option was seen,
  suppresses `-static-libgo` itself after converting that request into `library = 2`,
  delays or reorders `-lm`, `-lpthread`, and `-lc` so `-lgo` lands before them.
- If needed it synthesizes `-o a.out` or a `.o`/`.s` output name from the first `.go` file.
- When linking with libgo it injects `-lgobegin`, then `-lgo` or the profiled variant, possibly bracketed by linker static/dynamic switches, and adds pthread/math/shared-libgcc/linker workaround options according to platform and static/split-stack rules.

## Dependencies
- Includes GCC driver headers: `config.h`, `system.h`, `coretypes.h`, `tm.h`, and `opts.h`.
- Depends on GCC option enums (`OPT_*`), target macros such as `TARGET_CAN_SPLIT_STACK`, and platform macros such as `HAVE_LD_STATIC_DYNAMIC` and `HAVE_SOLARIS_LD`.
- Uses utility routines like `lbasename`, `XCNEWVEC`, `XNEWVEC`, and `generate_option`.

## Integration points
- This file plugs directly into GCC’s language-driver hook chain for the Go frontend.
- `lang-specs.h` supplies the basic `.go` to `@go`/`go1` mapping, while this file handles the more dynamic option and library policy around that spec.
- Link ordering and static/shared decisions here must align with libgo, libgcc split-stack wrapping, and target linker behavior.

## Risks
- Small option-handling mistakes can produce wrong driver behavior only at link time, especially around split stack, static libgo, reordered libraries, or forced output synthesis.
- The code is full of target-conditional paths; unsupported or lightly tested configurations may regress without obvious local compile failures.
- The `library` tristate-plus-static mode encodes policy compactly but is easy to misread, making maintenance risky.

## Test/build signals
- Successful end-to-end GCC driver invocations for `go1`, mixed compile-only vs link steps, and static vs shared link scenarios are the primary signals.
- The forced `-g1` and `-o` behaviors are explicit compatibility mechanisms, so regression tests around multi-file `.go` compilation and debug-enabled assembly generation are important.
- Split-stack and static-pthread workaround handling are platform-sensitive build signals rather than pure frontend tests.
