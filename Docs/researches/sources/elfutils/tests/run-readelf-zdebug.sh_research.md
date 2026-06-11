# Research: sources/elfutils/tests/run-readelf-zdebug.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-readelf-zdebug.sh`
Purpose: extensive regression for `readelf` on linked binaries with compressed debug sections, covering `loc`, `aranges`, `ranges`, `macro`, `line`, and `frame`. Important configuration: generates multiple golden fragments and reuses them against uncompressed `testfile-debug` and compressed `testfile-zdebug`, adjusting only section names/offsets with `sed`. Dependencies are `readelf` and two fixtures produced with linker-side `--compress-debug-sections`. Integration role: end-to-end proof that decompression preserves higher-level DWARF/CFI interpretation. Risks/study notes: very brittle to producer-version and macro table changes; it covers both `.eh_frame` and `.debug_frame`, which is valuable ABI-tooling coverage.
