# Research: sources/elfutils/tests/run-unstrip-test3.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-unstrip-test3.sh`
Purpose: wrapper for a bug case where external tools may strip `SHF_INFO_LINK` from relocation sections, using `testfile-info-link*` fixtures. Its comments preserve the provenance of the sample and why `unstrip` must tolerate the damaged metadata. Integration role is robustness against imperfect external debuginfo pipelines.
