# Research: sources/elfutils/tests/run-elfgetzdata.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-elfgetzdata.sh`
- Purpose/integration: validates compressed-section data access across three loader modes (`read`, `mmap`, `mem`) and both GNU/gABI compression formats. The helper prints section name plus compression type and size, so the script checks both path-independence and format recognition.
- Risks/study notes: output is large and maintenance-heavy but gives good cross-product coverage. It verifies discovery and access semantics, not the exact decompressed bytes.
