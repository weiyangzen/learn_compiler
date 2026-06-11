# Research: sources/elfutils/tests/run-readelf-zp.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-readelf-zp.sh`
Purpose: checks `readelf -z -p` string dumping for compressed `.zdebug_str`. Important configuration: `-p.zdebug_str` must show compressed and uncompressed sizes and then a long list of string entries from the debug string table. Dependencies are `readelf` and `testfile-zdebug`. Integration role: complements structural compressed-section tests by validating payload decoding for string sections. Risk/study note: the output is intentionally verbose and compiler-macro heavy, so it is sensitive to fixture provenance.
