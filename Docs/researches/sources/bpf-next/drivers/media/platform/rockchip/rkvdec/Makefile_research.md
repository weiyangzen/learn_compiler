# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/Makefile

Source group: `group-002207-ae549b6e212a`
Grouped report: `Docs/researches/groups/group-002207-ae549b6e212a_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/Makefile`
Purpose: object list for the `rockchip-vdec` kernel module.

Important symbols/configuration:
- `obj-$(CONFIG_VIDEO_ROCKCHIP_VDEC) += rockchip-vdec.o` ties module build to the Kconfig symbol.
- `rockchip-vdec-y` aggregates the implementation units: core (`rkvdec.o`, `rkvdec-rcb.o`, `rkvdec-cabac.o`) plus codec/backend files for H.264, HEVC, VP9, and VDPU381/VDPU383 variants.

Integration role:
- Establishes link composition for the final decoder module.
- The split suggests a shared core with codec-specific frontends and hardware-generation-specific backends.

Risks:
- Build/link coverage depends on every listed compilation unit remaining compatible; this file is the first place variant skew shows up.
- HEVC backend objects are always compiled with the module even though the Kconfig snippet shown explicitly selects only H.264 and VP9 helper APIs.

Study notes:
- Use this file as the quick inventory of decoder feature slices before opening implementation files.
