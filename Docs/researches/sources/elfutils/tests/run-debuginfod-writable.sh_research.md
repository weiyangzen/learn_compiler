# Research: sources/elfutils/tests/run-debuginfod-writable.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-debuginfod-writable.sh`
- Purpose/integration: checks that `debuginfod-find` retrieves debuginfo successfully and stores cache entries read-only. It builds a test ELF, indexes it, downloads `debuginfo $BUILDID`, compares bytes against the indexed file, then asserts permissions are `-r--------`.
- Risks/study notes: permission checking is GNU `stat`-specific and string-based. This is a narrow policy test: it validates successful fetch plus final mode bits, not cache lifecycle more broadly.
