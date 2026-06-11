# Research: sources/elfutils/tests/run-readelf-test2.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-readelf-test2.sh`
Purpose: verifies hex dumping of a string-table section by name and by numeric index. Key configuration: `readelf -x .strtab testfile28` and `readelf -x 6 testfile28` must produce identical one-byte dumps. Dependencies are `readelf` and `testfile28`. Integration role: ensures section selectors are consistent across symbolic and numeric forms. Risk/study note: small test, but it catches off-by-one section-index handling.
