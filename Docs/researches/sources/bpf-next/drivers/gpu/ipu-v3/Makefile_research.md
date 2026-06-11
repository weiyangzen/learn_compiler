# Research: sources/bpf-next/drivers/gpu/ipu-v3/Makefile

Source group: `group-001848-093153e0dda6`
Grouped report: `Docs/researches/groups/group-001848-093153e0dda6_research.md`

## `sources/bpf-next/drivers/gpu/ipu-v3/Makefile`
- Builds the composite `imx-ipu-v3.o` from the core IPU submodules: common, CPMEM, CSI, DC, DI, DP, DMFC, IC, CSC, image-convert, SMFC, and VDI.
- Conditionally adds `ipu-pre.o` and `ipu-prg.o` under `CONFIG_DRM`, so tiled-buffer preprocessing is a DRM-only extension in this slice.
- The file effectively documents subsystem layering: shared core always present, display-format helper blocks optional.
