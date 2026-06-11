# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7981-eth.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7981-eth.c`
- Purpose: MT7981 Ethernet/SGMII gate provider.
- Important symbols/config: Uses hand-written `struct mtk_gate` initializers instead of `GATE_MTK` macros; separate descriptors for `ethsys`, `sgmiisys_0`, and `sgmiisys_1`.
- Dependencies/integration: Simple probe/remove; parents include top-generated names like `usb_tx250m`, `netsys_2x`, `sgm_325m`, and `netsys_wed_mcu`.
- Risks: Custom initializers are easy to diverge from helper macro conventions; maintenance must verify fields like `.ops` and `.regs` stay consistent.
- Study notes: Good example of the same clock framework used without the macro wrappers.
