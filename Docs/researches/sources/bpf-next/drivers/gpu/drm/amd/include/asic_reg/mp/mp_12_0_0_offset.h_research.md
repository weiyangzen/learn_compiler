# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_12_0_0_offset.h

Source group: `group-001502-021983449132`
Grouped report: `Docs/researches/groups/group-001502-021983449132_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_12_0_0_offset.h`
- Purpose: register offsets for `mp_12_0_0`, again as `mm...` plus `..._BASE_IDX` macros.
- Important symbols: MP0 mirrors the familiar `mmMP0_SMN_C2PMSG_32..103` contiguous range plus `IH_CREDIT`, `IH_SW_INT`, and `IH_SW_INT_CTRL`. MP1 defines `mmMP1_SMN_C2PMSG_32..103`, then `IH_*` and `FPS_CNT`.
- Dependencies/configuration: address-only header; field decoding must come from a matching mask header. All visible base indices remain `0`.
- Integration role: provides the MMIO/SMN addressing substrate for MP0/MP1 firmware mailbox traffic and interrupt-related control on the 12.0.0 IP block.
- Risks: compared with `mp_11_5_0_offset.h`, this visible map is smaller: no `MP1_SMN_C2PMSG_104..127` and no `EXT_SCRATCH*` offsets are present. Reusing tables or loops across versions without version-gating would be unsafe.
- Study notes: this file is structurally very close to the earlier offset headers, so version-specific differences matter more than the common pattern. The mailbox ranges are still contiguous, which suggests table-driven access remains practical where version checks exist.
