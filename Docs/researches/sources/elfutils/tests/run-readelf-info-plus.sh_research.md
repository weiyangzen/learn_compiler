# Research: sources/elfutils/tests/run-readelf-info-plus.sh

Source group: `group-004728-b4646ff000cc`
Grouped report: `Docs/researches/groups/group-004728-b4646ff000cc_research.md`

## `sources/elfutils/tests/run-readelf-info-plus.sh`
- Purpose: smoke test for `readelf --debug-dump=info+` when a split DWARF skeleton points at the wrong `.dwo` payload.
- Important mechanics: copies `testfile-world5.dwo` to `testfile-hello5.dwo` and only checks that `testrun` succeeds, not a specific textual dump.
- Dependencies: `test-subr.sh`, `testfile-splitdwarf-5`, `testfile-world5.dwo`, temporary copied `testfile-hello5.dwo`, `readelf`.
- Integration role: guards against crashes or fatal lookup failures in the “wrong split-unit file found by name” path.
- Risks: because it does not assert output, it is a stability/non-crash test rather than a correctness test; subtle misrendering could pass.
- Study notes: `info+` is the feature under test, not plain `info`; the script specifically targets split-unit resolution logic.
