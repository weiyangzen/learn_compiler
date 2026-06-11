# Research: sources/bpf-next/drivers/gpu/drm/ingenic/Makefile

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/ingenic/Makefile`
- Purpose: build rules for the Ingenic DRM subsystem.
- Important symbols/config: `ingenic-drm-drv.o` is always part of `ingenic-drm.o`; `ingenic-ipu.o` is conditionally linked into the same module; DW-HDMI builds separately.
- Dependencies: Kbuild.
- Integration role: shows the main LCD controller driver is the module root, with IPU as an optional component.
- Risks: none.
- Study note: the conditional link of `ingenic-ipu.o` hints that the main driver can operate with or without component matching.
