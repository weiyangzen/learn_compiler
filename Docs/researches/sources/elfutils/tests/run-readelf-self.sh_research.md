# Research: sources/elfutils/tests/run-readelf-self.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-readelf-self.sh`
Purpose: smoke-test `readelf` against elfutils’ own binaries with a wide option set to ensure it does not crash. Important configuration: skips under `ELFUTILS_MEMORY_SANITIZER` with exit 77, then runs `testrun_on_self_quiet ${abs_top_builddir}/src/readelf -N -a -w`. Dependency is `test-subr.sh` and self-test file discovery from that helper. Integration role: minimal stability check rather than semantic validation. Risk/study note: it verifies survivability only, not exact output.
