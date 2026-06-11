# Research: sources/bpf-next/drivers/ata/pata_imx.c

Source group: `group-001047-30b1b86f58f1`
Grouped report: `Docs/researches/groups/group-001047-30b1b86f58f1_research.md`

## `sources/bpf-next/drivers/ata/pata_imx.c`
Freescale i.MX PATA platform driver for a single PIO-only libata port. It programs controller-specific timing bytes based on the SoC clock rate and ATA timing calculations.

- Important symbols: `struct pata_imx_priv` holds the enabled clock, MMIO base, and saved control register for suspend/resume; `pata_imx_set_timing()` computes byte register values for `PATA_IMX_ATA_TIME_*`.
- Timing/config: `pata_imx_set_piomode()` updates timing registers then toggles `PATA_IMX_ATA_CTRL_IORDY_EN` depending on `ata_pio_need_iordy()`. Static arrays `pio_t4`, `pio_t9`, `pio_tA` supply extra per-mode delays.
- Probe/init: `pata_imx_probe()` gets the IRQ, enables the functional clock, maps one MMIO resource, derives taskfile addresses from fixed offsets `PATA_IMX_DRIVE_DATA`/`CONTROL`, deasserts FIFO/ATA resets, enables interrupts, then activates with `ata_sff_interrupt`.
- Integration role: pure platform/of driver with `compatible = "fsl,imx27-pata"` and standard PM ops that save/restore controller state around clock gating.
- Risks/study notes: TODO explicitly says DMAengine support is missing; timing writes use `writeb`/`__raw_writel` without extra ordering commentary; only PIO4 is exposed.
