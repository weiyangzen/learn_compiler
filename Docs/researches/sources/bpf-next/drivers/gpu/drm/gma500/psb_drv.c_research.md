# Research: sources/bpf-next/drivers/gpu/drm/gma500/psb_drv.c

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_drv.c`
- Purpose: main DRM PCI driver: device-ID dispatch, load/unload, MMIO mapping, MMU/GTT/GEM bring-up, modeset init, IRQ setup, power integration, and module registration.
- Key symbols/config: `pciidlist[]` maps device IDs to `psb_chip_ops`/`oaktrail_chip_ops`/`cdv_chip_ops`; `psb_driver_load()` is the core bring-up path; `psb_driver_unload()` unwinds BIOS, MMU, GTT, mappings, and power; `psb_spank()` resets SGX; `psb_do_init()` programs BIF/GTT state.
- Dependencies/integration/risks: central integrator for nearly every file in this subset, especially `psb_drv.h` private state, power, OpRegion, MMU, chip ops, and modesetting helpers. Visible risks: error unwinding is long and stateful; MRST/Oaktrail auxiliary/LPC PCI discovery is platform-specific; some resources are conditionally aliased (`aux_reg = vdc_reg`) so teardown must avoid double-unmap.
