# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/cfg_space.c

Source group: `group-001685-010320ddb8cd`
Grouped report: `Docs/researches/groups/group-001685-010320ddb8cd_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/cfg_space.c`
- Purpose: emulates virtual PCI configuration space for a vGPU, including read/write filtering, BAR sizing/programming, power-state observation, and opregion hooks.
- Important symbols/config: writable bitmap `pci_cfg_space_rw_bmp`; core helpers `vgpu_pci_cfg_mem_write()`, `intel_vgpu_emulate_cfg_read()`, `intel_vgpu_emulate_cfg_write()`, `intel_vgpu_init_cfg_space()`, `intel_vgpu_reset_cfg_space()`; BAR tracking toggles `tracked` state for aperture mapping and GTT/MMIO trapping.
- Dependencies/integration: depends on `gvt.h`, host PCI resource sizing, opregion emulation handlers, and config-space constants from `intel_pci_config.h`. It forms the guest-visible PCI identity/control surface.
- Risks/study notes: only standard config bytes in the bitmap get RW/RW1C behavior; BAR writes must be 4-byte aligned; PMCSR handling just notices D3hot and marks `d3_entered`; class-code rewrite for non-primary VGA is explicit during init.
