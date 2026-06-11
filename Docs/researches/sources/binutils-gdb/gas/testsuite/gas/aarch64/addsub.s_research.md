# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/addsub.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/addsub.s`
- Purpose: broad positive test for AArch64 add/sub extended-register and shifted-register forms plus aliasing behavior.
- Important symbols/configuration: macro stack `adjust_rm`, `do_addsub_ext`, `do_extend`, `do_addsub_shift`, `do_shift`; uses `.irp` loops to sweep opcodes, widths, `SP/WSP`, `ZR`, extends, shifts, and shift amounts.
- Dependencies: assembler macro engine and AArch64 operand parsing/alias selection.
- Integration role: high-combinatorics regression test for operand normalization and encoding distinctions between extended-register and shifted-register forms.
- Risks: macro-heavy structure can hide which individual combinations are intended to fail or alias differently; comments note TODO for immediate forms.
- Study notes: comments document one subtle rule: 64-bit instructions use `Wm` vs `Xm` depending on explicit/implicit extension kind.
