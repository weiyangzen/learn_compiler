# Research: sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-3b.s

Source group: `group-000499-222dd1198ac6`
Grouped report: `Docs/researches/groups/group-000499-222dd1198ac6_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-3b.s`
Purpose: contrasting ARM attribute fixture with newer CPU/FPU features (`arm9e`, `neon`, ARM+Thumb-2, VFPv3/NEON, stricter ABI choices). Integration: merged against `3a` to test winner/conflict logic across many tags at once; risk is that numeric tag semantics are ABI-defined, so even “small” value changes alter expected diagnostics/output.
