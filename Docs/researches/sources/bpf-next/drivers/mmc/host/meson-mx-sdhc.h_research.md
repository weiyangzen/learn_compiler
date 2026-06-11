# Research: sources/bpf-next/drivers/mmc/host/meson-mx-sdhc.h

Source group: `group-002318-2827c0881e4e`
Grouped report: `Docs/researches/groups/group-002318-2827c0881e4e_research.md`

## `sources/bpf-next/drivers/mmc/host/meson-mx-sdhc.h`
- Purpose: shared register/bitfield definitions for the Meson MX SDHC clock helper and host driver.
- Important symbols: register offsets such as `MESON_SDHC_SEND`, `CTRL`, `STAT`, `CLKC`, `PDMA`, `ICTL`, `ISTA`, `SRST`, `ENHC`, and `CLK2`; bitfields describe command composition, bus width, DMA/PIO response readback, interrupts, resets, and RX/SD clock phases.
- Dependencies: only `linux/bitfield.h` plus users of the header; it also declares `meson_mx_sdhc_register_clkc()`.
- Integration role: this header is the stable local interface between `meson-mx-sdhc-clkc.c` and `meson-mx-sdhc-mmc.c`, and centralizes SoC register semantics.
- Risks/study notes: many driver behaviors are encoded through `FIELD_PREP/FIELD_GET` on these masks, so wrong mask widths would silently corrupt command and timing programming; `SEND_TOTAL_PACK` and `CTRL_PACK_LEN` especially shape maximum block count and sub-512-byte handling.
