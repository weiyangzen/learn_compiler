# Research: sources/elfutils/tests/run-large-elf-file.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-large-elf-file.sh`
Purpose: stress/regression suite for very large ELF files (>4GB) plus DWP CU-index-overflow fixtures.

Important symbols/configuration: environment gating for 64-bit host/binary, disk space, memory, and disk throughput; helper `test_file()` mutates fixtures with `addsections`, then runs `readelf`, `strip`, `elflint`, `unstrip`, and `elfcmp`. Later blocks validate overflowed CU/DWP section info and split-unit recovery.

Dependencies/integration: heavy dependence on built tools (`addsections`, `readelf`, `strip`, `elflint`, `unstrip`, `elfcmp`, `cu-dwp-section-info`, `get-units-split`), shell tools (`stat`, `free`, `dd`, `timeout`), and large fixtures.

Risks/study notes: highly environment-sensitive and expensive; intentionally skips under inadequate resources. The overflow fixtures are especially relevant for 64-bit offset arithmetic and DWP index parsing robustness.
