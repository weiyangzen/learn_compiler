# Research: sources/bpf-next/drivers/iommu/irq_remapping.h

Source group: `group-002054-acea5ef15cdd`
Grouped report: `Docs/researches/groups/group-002054-acea5ef15cdd_research.md`

## `sources/bpf-next/drivers/iommu/irq_remapping.h`
- Purpose: private shared header for interrupt-remapping backends inside the IOMMU subsystem.
- Important symbols: `struct irq_remap_ops` defines the backend ABI: `prepare`, `enable`, `disable`, `reenable`, and `enable_faulting`, plus a capability bitmask.
- Configuration behavior: under `CONFIG_IRQ_REMAP`, it exposes shared globals and backend instances `intel_irq_remap_ops`, `amd_iommu_irq_ops`, and `hyperv_irq_remap_ops`. Without the config, it collapses some globals to constants to compile out the feature cheaply.
- Integration role: consumed by `irq_remapping.c` and backend implementations, but intentionally hidden from non-IOMMU code.
- Risks: the `capability` field is an `int` bitmask indexed by `enum irq_remap_cap`; width assumptions matter if that enum grows. Stubbed `#define` fallbacks only cover a subset of symbols, so callers must be config-aware.
- Study notes: this is the narrow contract surface for backend drivers; changes here ripple into all architecture-specific remappers.
