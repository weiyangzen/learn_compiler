# Research: sources/elfutils/tests/run-readelf-z.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-readelf-z.sh`
Purpose: validates compressed-section metadata rendering under `readelf -z -S` for GNU-style `.zdebug_*` and gABI `SHF_COMPRESSED` sections across 32/64-bit and little/big-endian fixtures. Key configuration: eight fixtures cover name changes, flag `C`, compression type labels (`GNU ZLIB` vs `ELF ZLIB (1)`), and alignment reporting. Dependencies are `readelf` plus many prepared testfiles. Integration role: primary contract for section-header presentation of compressed debug sections. Risks/study notes: section counts, offsets, and alignment fields are hard-coded; endian/word-size coverage is good.
