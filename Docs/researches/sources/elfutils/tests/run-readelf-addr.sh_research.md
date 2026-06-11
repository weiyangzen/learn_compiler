# Research: sources/elfutils/tests/run-readelf-addr.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-readelf-addr.sh`
Purpose: validates `readelf --debug-dump=addr` on split-DWARF address tables for DWARF4 GNU Fission and DWARF5.

Important symbols/configuration: fixtures `testfile-splitdwarf-4` and `testfile-splitdwarf-5`; expected output contrasts table headers, offsets, and `Addresses start at offset` semantics (`0x0` vs `0x8`/`0xa8`).

Dependencies/integration: depends on `src/readelf` and split-DWARF fixtures. Integration role is `.debug_addr` decoding across format generations.

Risks/study notes: this is a useful comparative test for real header-layout differences between DWARF4 Fission and DWARF5. Address-to-symbol annotations also verify symbol resolution in dumps.
