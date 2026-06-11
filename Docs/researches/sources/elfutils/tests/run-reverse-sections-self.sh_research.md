# Research: sources/elfutils/tests/run-reverse-sections-self.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-reverse-sections-self.sh`
Purpose: self-tests `elfcopy --reverse-offs` plus round-trip stability on elfutils’ own files. Important symbols/configuration: helper `test_reverse_self`, temporary `.rev` outputs, `elfcmp` equivalence checks, `elflint --gnu`, and in-place `elfrdwrnop`; iterates over `$self_test_files` while skipping bitcode via `is_obj_bitcode`. Dependencies are several built tools and helper variables from `test-subr.sh`. Integration role: regression for section-offset permutation logic without semantic file changes. Risks/study notes: especially targets ET_REL but probes other kinds too; skipping bitcode implies the transformation is ELF-only.
