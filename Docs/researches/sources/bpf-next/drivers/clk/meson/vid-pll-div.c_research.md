# Research: sources/bpf-next/drivers/clk/meson/vid-pll-div.c

Source group: `group-001115-dcd74d1b5cb5`
Grouped report: `Docs/researches/groups/group-001115-dcd74d1b5cb5_research.md`

## `sources/bpf-next/drivers/clk/meson/vid-pll-div.c`
- Purpose/integration: Implements read-only recalc logic for a programmable fractional video PLL divider using a hard-coded table of known `(val, sel) -> multiplier/divider` encodings. Exported op set is `meson_vid_pll_div_ro_ops`.
- Important details/risks: `_get_table_val()` is a strict decoder over `vid_pll_div_table`; `meson_vid_pll_div_recalc_rate()` returns zero on unknown register combinations and logs only at debug level. The file intentionally does not support programming new divider states, so consumers like S4 video clocks rely on firmware/bootloader-established valid encodings.
