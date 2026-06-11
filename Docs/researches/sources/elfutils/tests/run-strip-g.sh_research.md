# Research: sources/elfutils/tests/run-strip-g.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-strip-g.sh`
Purpose: checks `strip -g` behavior when splitting debug info, ensuring the main output keeps a symtab and the detached debug file does not. Important configuration: compiles a small `a.out`, runs `strip -g -o strip.out -f debug.out`, then greps `readelf -S` output for `SYMTAB`; repeats on `testfilearm` and `testfileaarch64` to cover `.debug_frame` data-marker cases. Dependencies are `${CC}`, `strip`, `readelf`, and those fixtures. Integration role: regression for debug-only stripping semantics across architectures. Risk/study note: the script tests presence/absence of `SYMTAB`, not deeper symbol correctness.
