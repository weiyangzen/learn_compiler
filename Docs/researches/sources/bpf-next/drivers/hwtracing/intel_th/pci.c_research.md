# Research: sources/bpf-next/drivers/hwtracing/intel_th/pci.c

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/intel_th/pci.c`
- PCI transport driver that discovers Intel TH hardware, maps BARs, allocates IRQ vectors, applies per-device quirks/capabilities, and hands resources to `intel_th_alloc()`.
- Important symbols: BAR index enum, `intel_th_pci_probe/remove`, quirk tables `intel_th_1x_multi_is_broken` and `intel_th_2x`, large `intel_th_pci_id_table`.
- Dependencies/integration: depends on `pci_ids.h` ID constants and `intel_th_alloc()` from core; assigns controller-level `activate/deactivate` hooks that twiddle PCI config register `NPKDSC`.
- Risks/study notes: `intel_th_pci_deactivate()` writes the same `NPKDSC_TSACT` bit as activate, so semantics rely on hardware interpretation rather than toggling; resource array layout must stay aligned with `enum th_mmio_idx`.
