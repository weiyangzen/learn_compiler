# Research: sources/automake/t/list-of-tests.mk

## Purpose
Declares the Automake testsuite inventory, including expected failures, Perl tests, performance tests, and the ordered list of handwritten test scripts.

## Important APIs/Data Structures
- Make variables exported by the fragment: `XFAIL_TESTS`, `handwritten_TESTS`, `perf_TESTS`, `perl_TESTS`, `perl_fake_XFAIL_TESTS`. These are the primary data structures consumed by Automake or the generated `Makefile` logic.
- Runtime/build helpers referenced by rules: `sed`, `grep`.

## Control Flow
- The fragment defines grouped test lists first and then expands them into `handwritten_TESTS`, with ordering chosen partly for runtime characteristics during concurrent test runs.
- `make` includes this file indirectly through `local.mk`, so the lists here directly control testsuite membership and distribution.

## Dependencies
- External tools invoked or assumed: `grep`, `test`, `sed`, `cp`, `rm`, `date`. These form the observable dependency chain for the scenario.

## Integration Points
- Serves as the canonical hand-maintained registry that `local.mk` imports to populate `TESTS`, `EXTRA_DIST`, and expected-failure groupings.
- Its grouped variables are consumed by Automake-generated test harness rules, so edits here change both execution coverage and testsuite metadata.

## Risks
- The file is an inventory/driver fragment, so ordering and inclusion mistakes can silently change what the testsuite runs or distributes.
- Duplicate, stale, or misclassified entries can affect XFAIL handling and execution order without producing obvious syntax errors.

## Test/Build Signals
- Observable build signals are the resulting variable expansions and rules for `XFAIL_TESTS`, `handwritten_TESTS`, `perf_TESTS`, `perl_TESTS`, `perl_fake_XFAIL_TESTS`, which downstream Automake generation and `make check` consume.
