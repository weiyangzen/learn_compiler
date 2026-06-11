# Research: sources/elfutils/tests/run-stack-demangled-test.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-stack-demangled-test.sh`
Purpose: same core-stack scenario as the raw-name tests, but for demangled output when demangler support is enabled. Important configuration: skips with exit 77 under `ELFUTILS_DISABLE_DEMANGLE`, then checks normal `fu(int)` naming, `-s` source output, and `-i` inline expansion with and without source lines. Dependencies are `stack`, the same core/binary fixtures, and demangler availability. Integration role: ensures demangling does not disturb inline-frame enumeration or source attribution. Risk/study note: only the displayed names differ from raw tests, which makes this a focused UI-layer regression.
