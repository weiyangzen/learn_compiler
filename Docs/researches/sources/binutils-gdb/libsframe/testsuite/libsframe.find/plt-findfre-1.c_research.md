# Research: sources/binutils-gdb/libsframe/testsuite/libsframe.find/plt-findfre-1.c

Source group: `group-000529-669534d9b467`
Grouped report: `Docs/researches/groups/group-000529-669534d9b467_research.md`

## `sources/binutils-gdb/libsframe/testsuite/libsframe.find/plt-findfre-1.c`
- Regression test for `SFRAME_V3_FDE_PCTYPE_MASK` behavior, modeling repeated PLT stubs with one repeating FRE pattern.
- `add_plt_fde1` creates a PC-mask FDE covering five 16-byte PLT entries with three FREs at offsets `0`, `6`, and `0xc`.
- Test probes PLT1 and PLT4 to confirm modulo-by-`rep_block_size` behavior, then checks that a nonexistent PLT6 is rejected.
- Dependencies: encoder, decoder, `sframe_find_fre`, and default-FDE CFA accessor.
- Integration role: directly validates the `pc_offset % rep_block_size` path in `sframe_fre_check_range_p`.
- Risks/study notes: very format-specific; useful for linker/runtime PLT unwind correctness.
