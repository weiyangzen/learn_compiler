# Research: sources/elfutils/tests/run-funcscopes.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-funcscopes.sh`
Purpose: checks `funcscopes` output for inline scope reconstruction from DWARF, specifically an inline `incr` function inside `testfile25`.

Important symbols/configuration: `testrun_compare ${abs_builddir}/funcscopes -e testfile25 incr`; expected output includes CU range, inlined source extent, nested symbol `incr`, and local `x`.

Dependencies/integration: uses `test-subr.sh`, fixture `testfile25`, and built tool `funcscopes`. It exercises DIE/scope walking rather than line-table-only behavior.

Risks/study notes: expected paths include an absolute build path, so fixture reproducibility matters. This is a narrow but useful probe of inline DIE nesting and local variable reporting.
