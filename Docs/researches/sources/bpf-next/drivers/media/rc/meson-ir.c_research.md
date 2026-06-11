# Research: sources/bpf-next/drivers/media/rc/meson-ir.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/meson-ir.c`
Purpose: platform receiver driver for Amlogic Meson IR blocks, supporting either raw/software decode on older SoCs or hardware NEC decode on newer ones. Important symbols are the register field macros, `struct meson_ir_protocol` timing table, `meson_ir_hw_decoder_init()`, `meson_ir_sw_decoder_init()`, IRQ handler paths for raw vs scancode mode, and per-compatible `meson_ir_param` match data. Dependencies include regmap, rc-core, OF matching, PM hooks, and NEC scancode conversion helpers. Risks/study notes: only NEC hardware decode is implemented in the visible protocol table; suspend/shutdown intentionally switch hardware back toward NEC defaults to support bootloader wake behavior.
