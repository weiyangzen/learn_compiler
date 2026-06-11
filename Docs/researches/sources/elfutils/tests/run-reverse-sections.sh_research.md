# Research: sources/elfutils/tests/run-reverse-sections.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-reverse-sections.sh`
Purpose: same reverse-offset validation as the self-test, but against a curated cross-architecture fixture set. Important configuration: helper `test_reverse` runs `elfcopy --reverse-offs`, `elfcmp`, `elflint`, and `elfrdwrnop` on eight chosen files spanning 32/64-bit, big/little-endian, and ET_REL/non-ET_REL. Dependencies are the listed fixtures and local tools. Integration role: broader compatibility matrix for section-order rewriting. Risk/study note: comments explicitly exclude legal-but-uninteresting cases with section headers in the middle of the file.
