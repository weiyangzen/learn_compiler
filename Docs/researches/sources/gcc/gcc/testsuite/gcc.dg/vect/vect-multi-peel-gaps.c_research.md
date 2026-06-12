# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-multi-peel-gaps.c

## Purpose
Covers peeling decisions for loops with grouped or gapped accesses that stress alignment handling.

## Important APIs/data structures
Visible top-level functions are `initialise_s`, `main`, `intrapred_luma_16x16`. File-scope fixtures or buffers include `sptr`. Important supporting interfaces include headers `sys/mman.h`, `stdio.h`, `tree-vect.h`.

## Control flow
The visible control-flow skeleton contains 1 `for` loop(s) and 0 `while` loop(s). Branching and exit behavior includes 1 `if` branch(es), 2 `return` site(s). A `main`-style harness gates execution with `check_vect()` before running the kernel under test.

## Dependencies
Direct source dependencies are `sys/mman.h`, `stdio.h`, `tree-vect.h`. Effective-target gating requires `mmap`, which means the testcase is intentionally tied to vectorizer capabilities available only on certain targets or configurations. The file also injects optimization or vectorizer options through 1 inline `dg-add-options`/`dg-additional-options` directive(s).

## Integration points
No explicit `dg-do` appears, so the testcase relies on the standard `gcc.dg` harness defaults for this source file. Harness directives seen here include `dg-additional-options`, `dg-require-effective-target`, `dg-final`. 1 dump-scan assertion(s) tie the source to specific vectorizer or optimizer diagnostics, making the file part of GCC’s regression contract rather than just a semantic test. `check_vect()` integrates the source with `tree-vect.h` runtime gating so unsupported targets can skip execution cleanly.

## Risks
The biggest maintenance risk is brittleness in dump-text matching: benign pass-manager, naming, or diagnostics changes can break the test even when generated code remains acceptable. Target gates and hand-picked options make behavior sensitive to backend capability changes, option defaults, and cost-model adjustments across architectures. Alignment and aliasing assumptions are part of the test shape, so refactoring declarations or pointer qualifiers could silently change which vector path GCC chooses.

## Test/build signals
Source metrics: 64 line(s), 2159 byte(s), 1 visible loop(s), and 3 top-level function definition(s). Build mode markers are implicit; the actionable signals come from the inline harness directives and any self-checking entrypoint. Harness markers: 3 total `dg-*` line(s), 1 dump-scan assertion(s), and 1 effective-target requirement(s). Runtime signal: the file contains executable validation logic that can fail with `abort`/`__builtin_abort` if vectorized execution changes results.
