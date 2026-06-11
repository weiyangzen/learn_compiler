# Research: sources/elfutils/tests/run-readelf-twofiles.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-readelf-twofiles.sh`
Purpose: confirms `readelf` handles repeated input files on one command line, especially for DWARF loclist dumping. Key configuration: first a quiet `-w` run on `testfile14 testfile14`, then `--debug-dump=loc` must emit two labeled copies of the same `.debug_loc` output. Dependencies are `readelf`, `testfile14`, and `test-subr.sh`. Integration role: catches state leakage between sequential file arguments. Risk/study note: duplicated headings and repeated CU output are intentional and easy to regress with shared buffers.
