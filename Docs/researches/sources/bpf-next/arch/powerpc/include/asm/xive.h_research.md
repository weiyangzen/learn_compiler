# Research: sources/bpf-next/arch/powerpc/include/asm/xive.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/xive.h`
Purpose: declares the XIVE frontend/backend API, per-IRQ/per-queue data structures, and runtime feature checks for native and spapr XIVE. Dependencies/integration: tied to OPAL, MMIO TIMA/ESB pages, SMP bring-up, KVM virtualization support, and interrupt routing; risk/study note: `struct xive_irq_data` caches ESB/MMIO state and software `saved_p`/`stale_p` bookkeeping, making correctness depend on synchronization with hardware queue state.
