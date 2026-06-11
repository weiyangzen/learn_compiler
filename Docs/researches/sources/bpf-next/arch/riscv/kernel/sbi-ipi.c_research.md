# Research: sources/bpf-next/arch/riscv/kernel/sbi-ipi.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/sbi-ipi.c`
Provides an SBI-backed IPI provider when no arch virtual IPI range already exists. It multiplexes several logical IPIs over one hardware/software interrupt line.

Key flow: `sbi_ipi_init()` finds the INTC irqdomain, maps `RV_IRQ_SOFT`, creates muxed IPIs with `ipi_mux_create(BITS_PER_BYTE, sbi_send_ipi)`, installs chained handler `sbi_ipi_handle()`, and registers CPU hotplug startup callback `sbi_ipi_starting_cpu()`. `riscv_sbi_for_rfence` is a static key enabled once the SBI IPI extension is used, allowing RFENCE codepaths to avoid extra interrupt context switches.

Dependencies include irqdomain, irqchip chained handlers, SBI send-IPI support, and generic IPI muxing. Risk points are init-order assumptions and the fixed mux width of `BITS_PER_BYTE`.
