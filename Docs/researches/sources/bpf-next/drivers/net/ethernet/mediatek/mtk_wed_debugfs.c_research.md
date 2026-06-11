# Research: sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed_debugfs.c

Source group: `group-002547-a7ba5f5137ef`
Grouped report: `Docs/researches/groups/group-002547-a7ba5f5137ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed_debugfs.c`
- Purpose: adds debugfs views for WED TX/RX/AMSDU/RTQM/RRO state plus ad hoc register read/write access.
- Important symbols/config: `reg_dump` table format and `DUMP_*` macros; `dump_wed_regs`; show functions `wed_{txinfo,rxinfo,amsdu,rtqm,rro}_show`; `mtk_wed_hw_add_debugfs()` creates per-instance `wedN` directories with `regidx`, `regval`, and state dump files.
- Dependencies: seq_file, public SoC WED types, private `mtk_wed.h`, and `mtk_wed_regs.h`.
- Integration role: operational observability for complex WED state machines and ring plumbing, keyed off `struct mtk_wed_hw`.
- Risks/study notes: `reg_dump.mask` is stored but never applied in `dump_wed_regs()`, so entries created with `DUMP_WED_MASK` print raw register values under field names; several tables show copy/paste smells in the visible code, so some debug output labels may not match the actual register being read.
