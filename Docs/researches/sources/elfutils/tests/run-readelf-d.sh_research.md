# Research: sources/elfutils/tests/run-readelf-d.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-readelf-d.sh`
Purpose: checks standard `readelf -d` dynamic-segment output including the linked string-table section reference.

Important symbols/configuration: fixture `testlib_dynseg.so`; expected header includes `Link to section: [ 3] '.dynstr'` plus the same 23 dynamic entries seen in `-Dd`.

Dependencies/integration: depends on `src/readelf` and the shared library fixture. Integration role is CLI-format regression for dynamic segment dumps.

Risks/study notes: narrow textual coverage. Best read together with `run-readelf-Dd.sh` to see output-mode differences.
