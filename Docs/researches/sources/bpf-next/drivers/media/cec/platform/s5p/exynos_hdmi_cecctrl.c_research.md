# Research: sources/bpf-next/drivers/media/cec/platform/s5p/exynos_hdmi_cecctrl.c

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/cec/platform/s5p/exynos_hdmi_cecctrl.c`
- Purpose: implements the hardware-facing Exynos/S5P CEC register operations used by the main driver.
- Important symbols: `s5p_cec_set_divider`, `s5p_cec_enable_rx`, interrupt mask helpers, reset helpers, `s5p_cec_copy_packet`, `s5p_cec_get_status`, `s5p_cec_get_rx_buf`.
- Dependencies/integration: direct byte MMIO through `readb`/`writeb`, PMU register programming through `regmap_read/write`, register definitions from `regs-cec.h`.
- Risks: `div_val = CEC_DIV_RATIO * 0.00005 - 1` mixes integer storage with floating-point literal style; in C this becomes a truncated constant expression, so intent should be checked carefully. `s5p_cec_get_rx_buf()` builds a debug string with `sprintf` into a fixed 40-byte buffer; 16 bytes fit exactly as `"xx "`*16 plus terminator is tight but safe only if size assumptions never change.
- Study notes: TX buffer registers are spaced by 4 bytes (`BUFF0 + i * 4`), not tightly packed. Broadcast detection is based on low nibble of header byte.
