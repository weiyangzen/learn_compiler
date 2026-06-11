# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvfw/flcn.h

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvfw/flcn.h`
Common Falcon loader/bootloader descriptor schemas. It covers `loader_config` / `_v1` and bootloader DMEM descriptors across versions, with dump prototypes. Integration role: enables subdev code to interpret firmware bootstrap payloads for Falcon microcontrollers; study note: versioning mainly switches 32-bit DMA bases to 64-bit packed forms.
