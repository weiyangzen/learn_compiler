# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_spi_regs.h

Source group: `group-001010-e0392abb0b4a`
Grouped report: `Docs/researches/groups/group-001010-e0392abb0b4a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_spi_regs.h`
- Auto-generated register offsets for the PSOC SPI controller, closely matching a Synopsys DesignWare SSI style register map.
- Important symbols: controller configuration (`CTRLR0/1`, `MWCR`, `SSIENR`, `SER`, `BAUDR`), FIFO thresholds and levels, status and interrupt registers, 36 data registers (`DR0..DR35`), receive sample delay, and ID/version registers.
- Integration role: provides the raw SPI MMIO surface for firmware-loading or peripheral access. Risks are standard controller-programming hazards: ordering around `SSIENR`, interrupt-clear side effects, and choosing the right data register count. Study notes: the presence of many `DRn` registers means accesses may be word-windowed rather than a single FIFO port abstraction.
