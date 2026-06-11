# Research: sources/elfutils/tests/run-readelf-Dd.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-readelf-Dd.sh`
Purpose: checks `readelf -Dd` dynamic-segment printing, specifically without section-link annotation.

Important symbols/configuration: fixture `testlib_dynseg.so`; expected output shows 23 dynamic entries with segment address/offset and tags like `PLTGOT`, `JMPREL`, `VERNEEDNUM`.

Dependencies/integration: depends on `src/readelf` and the shared library fixture. It complements `run-readelf-d.sh` by exercising the `-D` variant output mode.

Risks/study notes: output differs subtly from `-d`; the missing “Link to section” line is intentional. Useful for CLI-format regression, not parser depth.
