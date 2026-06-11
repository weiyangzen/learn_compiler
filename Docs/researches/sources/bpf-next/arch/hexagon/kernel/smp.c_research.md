# Research: sources/bpf-next/arch/hexagon/kernel/smp.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/smp.c`
Purpose: SMP bring-up and IPI handling for VM-backed CPUs. Key items: per-CPU `ipi_data.bits`, `handle_ipi()` loop over bit messages, `send_ipi()` posts VM interrupts starting at `BASE_IPI_IRQ`, `start_secondary()` reconstructs `THREADINFO_REG`, requests the local IPI IRQ, registers a dummy clockevent, and enters `cpu_startup_entry`, while `__cpu_up()` uses `__vmstart`. Dependencies/integration: tied to timer broadcast, scheduler IPIs, `init_mm`, IRQ core, and VM interrupt API. Risks/study: assumes shared MMU/TLB semantics across virtual processors; busy-waits on `cpu_online()`.
