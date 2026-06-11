# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_pci.c

Source group: `group-001690-b3676bad382f`
Grouped report: `Docs/researches/groups/group-001690-b3676bad382f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_pci.c`
Purpose: defines device-info tables, PCI ID matching, probe/remove/shutdown logic, resource validation, and driver registration for i915. Key symbols: extensive `intel_device_info` initializers/macros per platform/gen, `pciidlist[]`, `device_id_in_list()` plus `id_forced()/id_blocked()`, `i915_pci_probe()`, `i915_pci_remove()`, and register/unregister wrappers. Dependencies/integration: bridges Linux PCI core to i915 driver bring-up, applies `force_probe` policy, checks MMIO BAR validity, respects display-driver probe deferral, and runs live/perf selftests after probe. Risks/study notes: table ordering is significant for correct match specificity; platform feature macros encode much of the hardware contract for the rest of the driver, so this file is a major source of architectural capabilities and quirks.
