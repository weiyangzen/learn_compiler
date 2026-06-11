# Research: sources/elfutils/tests/run-strip-reloc-ko.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-strip-reloc-ko.sh`
Purpose: architecture matrix for relocation-preserving strip behavior on kernel modules. Important configuration: sources `strip-reloc-subr.sh`, loads ten `hello_*.ko` fixtures, and calls `runtest <file> 1` for each, indicating ET_REL-like expectations. Dependencies are the helper script, many kernel-module fixtures, and whatever tools `runtest` wraps. Integration role: important cross-arch coverage for relocation-bearing modules with debuginfo. Risk/study note: most of the actual assertions live in the helper; this script defines breadth, not logic.
