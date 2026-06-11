# Research: sources/bpf-next/arch/powerpc/include/asm/mpic_msgr.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/mpic_msgr.h`
- Purpose: interface for MPIC message registers, a mailbox-like interrupt mechanism.
- Important symbols/config: `struct mpic_msgr` tracks mapped register addresses, IRQ, lock, and allocation state; exported acquire/release/enable/disable APIs plus inline MMIO helpers `mpic_msgr_write/read/clear/set_destination/get_irq`.
- Dependencies/integration: uses SMP hard-CPU-ID mapping (`get_hard_smp_processor_id`), big-endian MMIO helpers, raw spinlocks. This slots into MPIC-backed inter-CPU or device-to-CPU signaling paths.
- Risks/study notes: destination programming writes `1 << hard_cpu_id`, so CPU-number vs hardware-ID mismatches matter; caller must honor ownership protocol from `mpic_msgr_get/put` to avoid register sharing races.
