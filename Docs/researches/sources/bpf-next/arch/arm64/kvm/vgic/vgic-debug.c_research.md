# Research: sources/bpf-next/arch/arm64/kvm/vgic/vgic-debug.c

Source group: `group-000740-bb3b0e9d93d9`
Grouped report: `Docs/researches/groups/group-000740-bb3b0e9d93d9_research.md`

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-debug.c`
Debugfs/seq-file dumping for VGIC distributor, IRQ state, and ITS device/event tables.

- Purpose: provide human-readable inspection of virtual interrupt controller state.
- Important symbols/configuration: `struct vgic_state_iter` and helpers for walking distributor/private IRQ/SPI/LPI space; `vgic_debug_*` seq ops print distributor and IRQ fields. `struct vgic_its_iter` and `vgic_its_debug_*` walk ITS device and ITE lists. Entry points are `vgic_debug_init()` and `vgic_its_debug_init()`.
- Dependencies: debugfs/seq_file, VGIC core APIs (`vgic_get_irq`, `vgic_get_vcpu_irq`, `vgic_put_irq`), xarray for LPIs, ITS lists, irqchip pending-state query for SGI-backed HW IRQs.
- Integration role: debug-only observability for live VM VGIC/ITS state, mounted under KVM debugfs.
- Risks: iterators rely on live data structures and mixed locking models (`irq_lock`, RCU, ITS mutex); debug output can race with state changes but is designed for inspection, not strict snapshots. The seq walkers must carefully manage lifetime and end conditions.
- Study notes: helpful for understanding how VGIC state is partitioned: distributor-global SPIs/LPIs, per-vCPU private IRQs, and ITS device/event mappings.
