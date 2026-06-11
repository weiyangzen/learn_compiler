# Research: sources/bpf-next/kernel/irq/ipi-mux.c

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/irq/ipi-mux.c`
Virtual-IPI multiplexer: packs several logical IPIs into bitfields over one physical per-CPU IPI, with per-CPU `enable`/`bits` state, an `irq_domain`, and a platform-provided `ipi_mux_send()` callback. `ipi_mux_send_mask()` sets pending bits with ordered atomics, `ipi_mux_process()` drains enabled bits into `generic_handle_domain_irq()`, and `ipi_mux_create()` allocates the linear domain/IRQs. Integration is with IRQ domains and percpu IRQ handling; biggest risks are memory-ordering correctness and the hard limit of `BITS_PER_TYPE(int)` virtual IPIs.
