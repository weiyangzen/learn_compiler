# Research: sources/bpf-next/drivers/gpu/drm/amd/include/renoir_ip_offset.h

Source group: `group-001575-94d7a1a39f9d`
Grouped report: `Docs/researches/groups/group-001575-94d7a1a39f9d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/renoir_ip_offset.h`
- Purpose: Renoir APU IP-block offset map, again expressed as both structured constants and flattened preprocessor macros.
- Important symbols/configuration: `MAX_INSTANCE` is `7`, `MAX_SEGMENT` is `5`. Compared with the Navi discrete-GPU headers, Renoir adds APU/SoC-centric blocks such as `ACP_BASE`, `DBGU_IO0_BASE`, `IOHC0_BASE`, `ISP_BASE`, and `L2IMU0_BASE`, while still carrying common blocks like `ATHUB`, `GC`, `MMHUB`, `NBIF0`, `SMUIO`, `UVD0`, and `USB0`.
- Dependencies: same minimal pattern as the other offset headers: plain C plus `__maybe_unused`. The content is declarative and likely generated from hardware register databases.
- Integration role: this header supplies Renoir-specific base addresses for display, multimedia, memory, IO, and management IP. The presence of blocks like `IOHC0`, `L2IMU0`, and `ISP` shows it is describing a more SoC-style integrated platform rather than a simpler discrete GPU layout.
- Risks: as with the other generated headers, zero-filled unused slots can hide indexing errors. There is also an internal consistency point to watch: the `DCN_BASE` struct initializer is visibly shorter than the earlier `MAX_INSTANCE`-sized patterns, relying on C aggregate zero-initialization; valid C, but less uniform and easier to misread.
- Study notes: Renoir reorders some segment meanings relative to Navi-family files. For example, `MP0_BASE`/`MP1_BASE`, `SMUIO_BASE`, and `HDA_BASE` place large aperture values in different segment positions, so code must treat segment numbers as ASIC-specific data, not stable semantics. The `GC_BASE` base also moves to `0x00002000`, distinct from the Navi12/Navi14 `0x00001260` pattern.
