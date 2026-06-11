# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/Makefile

Source group: `group-002515-f4fa8c11772b`
Grouped report: `Docs/researches/groups/group-002515-f4fa8c11772b_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/Makefile`
- Purpose: build manifest for the `igc` driver.
- Important symbols/config: `obj-$(CONFIG_IGC) += igc.o`; object list includes core MAC/PHY/NVM/PTP/TSN/XDP pieces; `igc-$(CONFIG_IGC_LEDS) += igc_leds.o` adds optional LED support.
- Dependencies/integration role: shows `igc` is a larger split driver than `igbvf`, with explicit PTP, TSN, dump, and XDP components linked into one module.
- Risks/study notes: optional LED object implies code in `igc.h` must tolerate LED support being absent.
