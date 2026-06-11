# Research: sources/bpf-next/drivers/pmdomain/sunxi/sun50i-h6-prcm-ppu.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pmdomain/sunxi/sun50i-h6-prcm-ppu.c`
Purpose: MMIO-backed genpd provider for a small set of Allwinner H6/H616 PRCM power rails, especially GPU. Important symbols: `sun50i_h6_ppu_desc`, `sun50i_h6_ppu_data`, `FLAG_PPU_ALWAYS_ON`, `FLAG_PPU_NEGATED`, and `sun50i_h6_ppu_power_status()` which XORs the hardware bit with `negated` to normalize on/off semantics. Dependencies/integration: platform DT match data selects H6 vs H616 domain tables, `pm_genpd_init()` publishes onecell domains, and register offsets are rebased from the full PRCM block via `PD_H6_PPU_OFFSET`. Risks/study notes: power transitions are blind `readl`/`writel` updates with no completion poll despite `iopoll.h` being included, so hardware failures/timeouts are not surfaced.
