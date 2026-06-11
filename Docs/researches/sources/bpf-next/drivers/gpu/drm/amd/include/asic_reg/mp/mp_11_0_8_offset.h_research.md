# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_0_8_offset.h

Source group: `group-001501-c6cdbefdc176`
Grouped report: `Docs/researches/groups/group-001501-c6cdbefdc176_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_0_8_offset.h`
- Purpose: MP 11.0.8-specific SMN register offsets for MP0/MP1 mailbox, interrupt, FPS counter, and extended scratch registers.
- Important symbols: MP0/MP1 `C2PMSG_32`-`103` retain the same contiguous ranges as MP 10.0; interrupt registers remain at `0x00c1`-`0x00c3` and `0x02c1`-`0x02c3`; MP1 adds `mmMP1_SMN_FPS_CNT` at `0x02c4` plus `mmMP1_SMN_EXT_SCRATCH0`-`7` at `0x03c0`-`0x03c7`.
- Dependencies: designed to be used with the matching `mp_11_0_8_sh_mask.h` and whatever SMN access layer selects ASIC-family-specific headers.
- Integration role: captures the register contract for this narrower 11.0.8 variant, especially the added scratch registers used for extra firmware-visible state exchange.
- Risks and study notes: compared with the broader `mp_11_0_offset.h`, this variant omits visible `ACTIVE_FCN_ID`, `PUB_CTRL`, and MMU-decoded PM registers, so code written against one header is not automatically portable to the other even though the mailbox ranges look nearly identical.
