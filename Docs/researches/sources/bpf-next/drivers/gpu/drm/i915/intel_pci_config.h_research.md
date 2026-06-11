# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_pci_config.h

Source group: `group-001693-9697536ff9fa`
Grouped report: `Docs/researches/groups/group-001693-9697536ff9fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_pci_config.h`
- Purpose: PCI config-space offsets, BAR indices, and bitfields used by i915 across older and newer generations.
- Important symbols: BAR selectors (`GEN*_MMADR_BAR`, `GEN12_LMEM_BAR`), `intel_mmio_bar()`, MCHBAR offsets, reset bits (`I915_GDRST`), chipset clock config registers (`HPLLCC`, `GCFGC`, etc.), ACPI/SCI/backlight-related fields.
- Dependencies/configuration: header-only definitions.
- Integration role: supports early MMIO mapping, chipset probing, clock interpretation, reset handling, and legacy display/platform setup.
- Risks: many offsets are generation-specific and overloaded across products; wrong BAR selection or mask use would break early probing badly.
- Study notes: `intel_mmio_bar()` encodes the high-level BAR-layout split: gen2, gen3, and gen4+.
