# Research: sources/gcc/gcc/testsuite/gcc.dg/Winfinite-recursion-2.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Winfinite-recursion` diagnostic behavior using the source pattern encoded in `Winfinite-recursion-2.c`. PR middle-end/88232 - Please implement -Winfinite-recursion Exercise warning with optimization.  Same as -Winfinite-recursion.c plus mutually recursive calls that depend on inlining. The harness fixes compiler mode with `-O2 -Wall -Winfinite-recursion`.

## Important APIs/Data Structures
Macros: `NORETURN`. Typedefs: `size_t`. Named data structures/types: `__jmp_buf_tag`, `__sigjmp_buf_tag`. Primary declared or defined functions: `abort`, `exit`, `int`, `nowarn_pfi_v`, `pfi_v`, `warn_fi_v`, `suppress_warn_fi_v`, `nowarn_fi_v`, `warn_if_i`, `nowarn_if_i`, `nowarn_switch`, `warn_switch`. GCC/library built-ins under test: `__builtin_longjmp`, `__builtin_malloc`. Key source forms: attribute annotations, aggregate types, array declarators with qualifiers or VLA forms, branching constructs that affect definite initialization or fallthrough analysis, pragma-based diagnostic state changes.

## Control Flow
Control flow is carried by 25 local function definition(s) that execute only enough statements to reach the targeted warning site. Any branching or loop syntax is present only to put the compiler into the right semantic context for the warning, not to model application behavior. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-O2 -Wall -Winfinite-recursion`. Effective-target gating: `nonlocal_goto`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Winfinite-recursion` path. It also exercises pragma-driven warning state transitions, so pragma handling and warning classification are part of the integration surface. Attribute merging and redeclaration compatibility logic are part of the integration path for this source. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule. The file contains `xfail` metadata, indicating a known fragility or an expected temporary mismatch on some targets/configurations. Target gating means behavior may legitimately vary across architectures or runtime environments.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -O2 -Wall -Winfinite-recursion. `dg-require-effective-target`: nonlocal_goto. Expected diagnostic counts: `message=12`, `warning=12`. Representative expected text: `-Winfinite-recursion`; `recursive call`; `-Winfinite-recursion`.
