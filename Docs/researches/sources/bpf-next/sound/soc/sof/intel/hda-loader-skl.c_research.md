# Research: sources/bpf-next/sound/soc/sof/intel/hda-loader-skl.c

Source group: `group-004388-eca1bcffaa44`
Grouped report: `Docs/researches/groups/group-004388-eca1bcffaa44_research.md`

## `sources/bpf-next/sound/soc/sof/intel/hda-loader-skl.c`
- Purpose: Skylake-specific fallback code loader using a simplified CLDMA stream setup rather than the generic HDA loader path.
- Important symbols: BDLE builder `cl_skl_cldma_setup_bdle()`, CLDMA stream/control helpers, ROM/core init `cl_dsp_init_skl()`, firmware copy loop `cl_skl_cldma_copy_to_buf()`, and boot entry `hda_dsp_cl_boot_firmware_skl()`.
- Dependencies: uses direct HDA stream descriptor programming, DMA buffers, generic core-control helpers from `hda-dsp.c`, and ROM status polling via the platform chip descriptor.
- Integration role: provides a platform-specific firmware boot implementation for the Skylake PCI module listed in the Makefile (`hda-loader-skl.o` alongside `skl.o`/`pci-skl.o`).
- Risks/study notes: the implementation assumes one physically contiguous DMA fragment and firmware size bounded by `HDA_SKL_CLDMA_MAX_BUFFER_SIZE` chunking; failure paths dump debug state and explicitly reset/power down cores.
