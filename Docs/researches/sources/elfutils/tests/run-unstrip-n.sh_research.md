# Research: sources/elfutils/tests/run-unstrip-n.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-unstrip-n.sh`
Purpose: validates `unstrip -n` mapping discovery from core files, covering a historical `librt.so.1` bug, PPC, and a case where some ELF headers are missing from the core and must be inferred. Important symbols are the exact expected hash/address records and the normalization step that filters out `libc.so.6` before diffing one output. Integration role is core-note and link-map interpretation in `unstrip`; risks are fixture-specific addresses/hashes and somewhat opaque diagnostics when only one mapping differs.
