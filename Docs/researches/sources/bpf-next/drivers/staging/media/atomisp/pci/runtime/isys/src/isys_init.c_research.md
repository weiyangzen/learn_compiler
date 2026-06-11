# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/src/isys_init.c

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/src/isys_init.c`
- Chooses and initializes either the older 2400 input system path or the 2401 virtual/resource-managed path.
- `ia_css_isys_2400_init` hardcodes channel/memory-region wiring via `input_system_csi_xmem_channel_cfg`; `ia_css_isys_2401_init` initializes all 2401 resource managers, sets DMA burst size, and enables ISYS IRQ status capture.
- Integration/risk notes: 2400 config is static and parameter-free in this view; 2401 init/uninit are mostly resource-manager orchestration.
