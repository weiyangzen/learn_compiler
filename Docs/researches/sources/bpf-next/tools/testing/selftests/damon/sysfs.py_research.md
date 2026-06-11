# Research: sources/bpf-next/tools/testing/selftests/damon/sysfs.py

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/damon/sysfs.py`
Purpose: high-level Python test that commits DAMON configs through sysfs and validates kernel in-memory state via the drgn dump helper. Important symbols: `dump_damon_status_dict()`, many `assert_*_committed()` helpers mapping user objects to dumped fields, and `main()` which tests default context, rich committed config, minimal online commit, and obsolete target handling. Dependencies: `_damon_sysfs`, `drgn_dump_damon_status.py`, drgn installed, and DAMON sysfs/runtime support. Integration role: strongest end-to-end verification of admin sysfs ABI because it checks both write success and internal state fidelity. Risks: depends on drgn availability and internal kernel struct mappings; hardcoded action/metric enum maps must track kernel definitions; a typo in action map key `'nohugeapge'` may hide intended coverage. Study notes: the script is effectively a schema validator for the Python object model against the live kernel representation.
