# Research: sources/bpf-next/drivers/mtd/devices/Kconfig

Source group: `group-002330-dc9b4690bae6`
Grouped report: `Docs/researches/groups/group-002330-dc9b4690bae6_research.md`

## `sources/bpf-next/drivers/mtd/devices/Kconfig`
- Purpose: Kconfig menu for self-contained MTD device drivers under `drivers/mtd/devices`.
- Important symbols/configuration: visible options include `MTD_DOCG3`, `MTD_SLRAM`, `MTD_PHRAM`, `MTD_MTDRAM`, `MTD_BLOCK2MTD`, `MTD_BCM47XXSFLASH`, `MTD_MCHP23K256`, `MTD_MCHP48L640`, `MTD_DATAFLASH`, `MTD_ST_SPI_FSM`, `MTD_POWERNV_FLASH`, and `MTD_INTEL_DG`; some have secondary knobs like `MTD_DATAFLASH_WRITE_VERIFY`, `PMC551` debug/bugfix flags, and BCH defaults gated by `MTD_DOCG3`.
- Dependencies: menu depends on `MTD!=n` and `HAS_IOMEM`; individual symbols add bus/arch dependencies such as `SPI_MASTER`, `PCI`, `BCMA_SFLASH`, `PPC_POWERNV`, or `AUXILIARY_BUS`.
- Integration role: controls which `.o` objects in the paired Makefile are built and which features are compiled into the kernel or modules.
- Risks and study notes: several drivers are architecture-limited or experimental; for this subset, `DOCG3` also selects BCH support, which matches the code’s hard dependency on BCH decoding.
