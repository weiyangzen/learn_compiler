# Research: sources/elfutils/tests/run-next-cfi-self.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-next-cfi-self.sh`
Purpose: self-smoke test for `next_cfi` and the underlying `dwarf_next_cfi` iteration path.

Important symbols/configuration: single `testrun_on_self ${abs_builddir}/next_cfi`.

Dependencies/integration: depends on the built `next_cfi` binary and harness self-test helper. It is a minimal sanity check rather than deep golden-output validation.

Risks/study notes: no output matching means only crashes/regressions are caught. Useful mostly as a toolchain/build sanity probe.
