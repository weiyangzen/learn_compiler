# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_10_0_offset.h

Source group: `group-001501-c6cdbefdc176`
Grouped report: `Docs/researches/groups/group-001501-c6cdbefdc176_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_10_0_offset.h`
- Purpose: register-offset map for MP 10.0 SMN-decoded mailbox and interrupt registers.
- Important symbols: MP0 message registers are contiguous from `mmMP0_SMN_C2PMSG_32` = `0x0060` to `_103` = `0x00a7`; MP1 mirrors that pattern at `0x0260` to `0x02a7`. Interrupt registers sit at `0x00c1`-`0x00c3` for MP0 and `0x02c1`-`0x02c4` for MP1, with `mmMP1_SMN_FPS_CNT` at `0x02c4`.
- Dependencies: consumers need the matching `*_sh_mask.h` file to interpret bitfields and likely include per-ASIC access helpers elsewhere in the AMD DRM stack.
- Integration role: provides the hard-coded register numbering that SMU/MP mailbox code must use when issuing commands or polling responses through SMN.
- Risks and study notes: `*_BASE_IDX` is uniformly `0`, so indexing flexibility is pushed out to caller code; this file is pure address metadata with no typing or access policy, so including the wrong ASIC revision header would silently redirect MMIO/SMN accesses.
