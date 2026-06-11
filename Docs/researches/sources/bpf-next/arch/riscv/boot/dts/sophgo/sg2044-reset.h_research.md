# Research: sources/bpf-next/arch/riscv/boot/dts/sophgo/sg2044-reset.h

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/boot/dts/sophgo/sg2044-reset.h`
Purpose: reset ID constants for Sophgo SG2044 DT bindings.

Important symbols/configuration: `RST_*` definitions cover AP subsystem, DMA, timers, GPIO/I2C/UART/SPI, DDR channels, cluster/scalar/tensor subsystem pieces, security engine, mailboxes, interrupt controllers.

Dependencies/integration: DTS-side numeric interface to the reset controller.

Risks: same ABI stability concern as other DT binding headers; domain naming is dense and topology-specific.

Study notes: IDs reflect a large tiled/multi-cluster SoC; useful for mapping reset topology even without DTS files.
