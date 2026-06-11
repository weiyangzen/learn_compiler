# Research: sources/elfutils/tests/run-annobingroup.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-annobingroup.sh`
Purpose: verifies that annobin-created ELF section groups survive `strip`, split-debug generation, `unstrip`, and bytewise comparison. Important operations are `readelf -g`, `strip -f`, `unstrip -o`, and `elfcmp`; it exercises three fixtures covering generic, i386 PIC/COMDAT, and x86_64 hot/unlikely group cases. Integration role is preserving section-group signatures/names across debug splitting and remerge paths. Risks: depends on exact section indexes and names, skips `elflint` for one case because unknown notes are tolerated, and fixture generation is commented rather than scripted inline.
