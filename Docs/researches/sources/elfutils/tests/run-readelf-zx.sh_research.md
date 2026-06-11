# Research: sources/elfutils/tests/run-readelf-zx.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-readelf-zx.sh`
Purpose: verifies hex dumping of compressed aranges sections with `readelf -z -x`, for GNU and gABI formats on 32/64-bit fixtures. Key configuration: expected headers include both compressed and uncompressed sizes, while the hex body reflects decompressed content. Dependencies are `readelf` and four compressed testfiles. Integration role: confirms that `-x` operates on logical section contents under `-z`, not raw compressed bytes. Risk/study note: useful for understanding whether `readelf` exposes post-decompression views consistently across formats.
