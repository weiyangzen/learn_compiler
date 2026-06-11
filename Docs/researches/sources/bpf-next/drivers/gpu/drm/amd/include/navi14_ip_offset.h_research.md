# Research: sources/bpf-next/drivers/gpu/drm/amd/include/navi14_ip_offset.h

Source group: `group-001575-94d7a1a39f9d`
Grouped report: `Docs/researches/groups/group-001575-94d7a1a39f9d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/navi14_ip_offset.h`
- Purpose: Navi14 IP offset header with the same generated pattern as Navi12: structured tables plus exhaustive `*_BASE__INSTx_SEGy` macros.
- Important symbols/configuration: `MAX_INSTANCE` is `7` and `MAX_SEGMENT` is `5`. The represented blocks closely mirror Navi12: `ATHUB`, `CLK`, `DF`, `DIO`, `DMU`, `DPCS`, `GC`, `HDA`, `NBIF0`, `PCIE0`, `SDMA`, `SMUIO`, `UMC`, `USB0`, `UVD0`, and others.
- Dependencies: standalone apart from kernel/C basics and `__maybe_unused`. As with the other IP headers, it is effectively declarative hardware metadata.
- Integration role: provides the Navi14-specific register topology for AMDGPU components that need compile-time IP base addresses. The consumer contract is the same as the other ASIC headers, enabling source to swap hardware definitions by including the right family header.
- Risks: this file contains visible alias-heavy mappings that can hide mistakes. `MP0_BASE` and `MP1_BASE` are identical in both the struct tables and macros here, unlike Navi12 where MP1 differs; `PCIE0_BASE` is also identical to `NBIF0_BASE`. If those are intentional aliases, consumers must not assume block names imply unique register spaces.
- Study notes: compared with Navi12, the main lesson is to watch for family-specific deltas in seemingly similar headers. The file is almost shape-compatible with Navi12, but key values differ in a few places and some blocks collapse onto the same offsets, so automated comparison across ASICs would be useful when studying driver selection logic.
