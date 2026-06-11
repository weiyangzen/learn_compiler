# Research: sources/bpf-next/arch/sh/boards/mach-sdk7786/irq.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-sdk7786/irq.c`
Purpose: initialize FPGA interrupt masking and route selected sources into CPU IRL pins. Important symbols: interrupt bit positions like `ETH_IRQ_BIT`, and `sdk7786_init_irq()` which enables priority encoding in `INTMSR`, clears status, unmasks Ethernet in `INTAMR`, and configures both IRL groups through `plat_irq_setup_pins()`. Dependencies/integration: uses the FPGA register accessor layer from `fpga.c`. Risks/study: this file does not create Linux IRQ mappings for each FPGA source; it configures upstream delivery only.
