# Research: sources/bpf-next/drivers/gpio/gpio-vf610.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-vf610.c`
- Purpose: Freescale/NXP VF610/i.MX ULP GPIO driver combining `gpio_generic_chip` data access with separate PORT-based IRQ control.
- Important symbols/config: `struct fsl_gpio_soc_data` selects layout differences (`have_paddr`, `have_dual_base`), per-pin cached IRQ type in `irqc[]`, chained handler reads `PORT_ISFR`, generic-chip backend uses `GPIO_PDIR/PDOR/PDDR`.
- Dependencies/integration: OF match data for VF610, i.MX7ULP, and i.MX8ULP families, optional `port` and `gpio` clocks, parent IRQ, pinctrl backend flags through `gpio_generic_chip_init()`.
- Risks/study notes: legacy-compatible dual-base fallback logic for some compatibles is subtle; IRQ enable/unmask rewrites the full PCR interrupt config from cached `irqc[]`, so a missing or stale type leaves the line disabled or misprogrammed.
