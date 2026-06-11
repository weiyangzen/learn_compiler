# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_5_offset.h

Source group: `group-001504-9336491c6d91`
Grouped report: `Docs/researches/groups/group-001504-9336491c6d91_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_5_offset.h`
- Purpose: updated register-offset header for MP IP `13_0_5`; it expands the visible register map and changes addressing metadata relative to `13_0_4`.
- Important symbols: MP0 still exposes `regMP0_SMN_C2PMSG_32` through `103` plus interrupt registers; MP1 exposes `regMP1_SMN_C2PMSG_32` through `127`, interrupt registers, `regMP1_SMN_FPS_CNT`, and a much larger scratch space from `EXT_SCRATCH0` through `EXT_SCRATCH31` with gaps only at `9`.
- Important symbols: this revision also includes `regMP1_FIRMWARE_FLAGS` in the `mp_SmuMp1Pub_CruDec` block at `0xbee009`, which is the only nonzero-looking global-style address in the file.
- Important configuration detail: every `*_BASE_IDX` here is `0`, unlike `13_0_4` where the same style of registers used base index `1`.
- Dependencies: this header pairs with the visible `mp_13_0_5_sh_mask.h`; it is otherwise a pure macro table.
- Integration role: supplies the address contract for SMU mailbox, interrupt, firmware-flag, FPS counter, and expanded scratch-register access in this hardware revision.
- Risks: the `BASE_IDX` shift from `1` to `0` is easy to overlook and could break register access if generic code assumes one convention. The enlarged scratch region also means code written against older revisions may ignore or mishandle available state.
- Study notes: this file is the clearest evidence of hardware-interface growth across revisions: more scratch registers, retained mailbox windows, and an explicit published firmware-flag register block.
