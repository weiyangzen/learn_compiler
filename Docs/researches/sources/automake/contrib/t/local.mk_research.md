# Research: sources/automake/contrib/t/local.mk

## Purpose
This make fragment registers the `contrib/`-focused tests that exercise experimental or third-party helper code shipped with Automake.

## Important APIs/data structures
- The main variable is `contrib_TESTS`, which enumerates four shell tests.
- `%D%` is Automake's per-directory substitution marker used in local make fragments.

## Control flow
The fragment is declarative: it appends `parallel-tests-html.sh`, `parallel-tests-html-recursive.sh`, `help-multilib.sh`, and `multilib.sh` to the test list for the `contrib/t` area.

## Dependencies
- Depends on the surrounding test harness machinery from the parent `t/local.mk` inclusion chain.
- Each listed test depends on scripts or macros in `contrib/`.

## Integration points
This file is the build-system hook that makes the listed `contrib` tests visible to the generated Automake testsuite. Without it, the shell tests would exist in the tree but not execute under `make check`.

## Risks
- Omission or stale paths here silently remove coverage for `contrib` features.
- Because the tests target less-central helper code, failures may be missed if this fragment is not included by the top-level testsuite.

## Test/build signals
- The direct signal is test enumeration: these scripts should appear in the generated testsuite and run under `make check`.
- A mismatch between this fragment and actual files produces missing-test or no-rule failures.
