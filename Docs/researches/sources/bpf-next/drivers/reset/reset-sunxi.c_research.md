# Research: sources/bpf-next/drivers/reset/reset-sunxi.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/reset-sunxi.c`
- Purpose: Allwinner early reset controller initialization for reset blocks required before normal device probing.
- Key symbols: `sunxi_reset_init()` manually maps reset registers, sets `active_low = true`, and registers `reset_simple_ops`; `sun6i_reset_init()` walks matching DT nodes during early init.
- Dependencies/integration: like `reset-socfpga.c`, this is pre-platform-driver setup based on raw OF address parsing and manual MMIO mapping.
- Risks/study notes: unlike the SoCFPGA version, `ioremap` failure jumps straight to `err_alloc` without releasing previously requested memory region, so this early path appears leak-prone on failure.
