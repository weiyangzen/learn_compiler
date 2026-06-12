# Research: sources/gcc/gcc/testsuite/gcc.dg/c99-vla-jump-2.c

## Purpose
This file is a GCC C testsuite regression test for bug 12913 around C99 variable-length arrays (VLAs) and label/goto semantics. Its job is to verify that the front end rejects `goto` transfers that enter the scope of a VLA declaration, while still accepting jumps that target labels outside any newly-entered VLA scope. Compared with `c99-vla-jump-1.c`, this variant broadens coverage by embedding the interesting jump in a much denser environment with many unrelated labels and gotos.

## Important APIs/Data Structures
- DejaGnu directives in comments drive the harness:
  - `dg-do compile` means the file is only compiled.
  - `dg-options "-std=iso9899:1999 -pedantic-errors"` forces strict C99 mode and promotes pedantic diagnostics to errors.
  - `dg-error "jump into scope of identifier with variably modified type"` marks functions that must fail compilation.
- The file has no runtime API. Its effective data structures are C block scopes containing VLA declarations such as `int b[n];`.
- The test matrix is encoded as 289 separate functions `fb0` through `fb288`, each representing one label/goto placement combination.

## Control Flow
- Each function is intentionally written as a compact, single-line program fragment with nested blocks, labels, and `goto` statements.
- The common pattern starts from a `goto a;` and varies where label `a` appears relative to VLA declarations in outer, inner, and sibling scopes.
- Supporting labels like `P0A`, `P01A`, `P02B`, `P03A`, and lowercase variants such as `p0A` or `p025A` add noise so the parser and semantic checker must reason about the exact target scope rather than a trivial control-flow graph.
- Functions without a trailing `dg-error` comment represent legal control-flow cases, typically when the jump lands before a VLA declaration or remains within an already-entered scope.
- Functions with `dg-error` represent illegal cases where `goto a;` would enter a block after one or more VLA declarations have come into scope.
- File-level signal:
  - 289 total test functions.
  - 177 functions are expected to produce the VLA scope-jump diagnostic.

## Dependencies
- Depends on GCC's C front-end implementation of C99 constraints for variably modified objects and block-scope jump validation.
- Depends on the DejaGnu/GCC testsuite harness interpreting `dg-*` directives embedded in comments.
- Uses only standard C99 syntax and no project-local headers or helper libraries.

## Integration Points
- Lives under `gcc.dg`, so it is integrated into the GCC C language regression suite rather than runtime libraries or code generation tests.
- It exercises semantic analysis paths that combine:
  - label binding,
  - `goto` target validation,
  - scope entry checks,
  - recognition that a VLA declaration creates a forbidden jump boundary.
- The file complements sibling tests mentioned in its header comments:
  - `c99-vla-jump-1.c` for simpler VLA cases,
  - `c99-vla-jump-3.c` and `-4.c` for variably modified typedef/pointer forms,
  - `c99-vla-jump-5.c` for `switch`-based variants.

## Risks
- The file is intentionally minimized for machine checking, not readability; future maintainers can easily misclassify a case if they edit a label location without re-deriving the scope boundary.
- Because the expected diagnostic is matched by message text, wording changes in GCC diagnostics can break the test even if semantic behavior remains correct.
- Dense one-line functions make it hard to audit whether all combinations are still represented or whether any accidental duplicates slipped in.
- The test only checks compile-time acceptance/rejection, so it does not distinguish parser failures from later semantic failures as long as the expected error text appears.

## Test/Build Signals
- Compiled only; no link or execution phase is expected.
- Strict build mode is explicit: `-std=iso9899:1999 -pedantic-errors`.
- A passing run means:
  - functions marked with `dg-error` emit the expected “jump into scope of identifier with variably modified type” diagnostic,
  - unmarked functions compile cleanly.
- Source-size signal:
  - 309 lines total, dominated by the enumerated function matrix rather than supporting infrastructure.
