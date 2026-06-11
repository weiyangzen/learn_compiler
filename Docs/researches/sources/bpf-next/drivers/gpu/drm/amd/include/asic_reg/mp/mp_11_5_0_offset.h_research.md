# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_5_0_offset.h

Source group: `group-001502-021983449132`
Grouped report: `Docs/researches/groups/group-001502-021983449132_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_5_0_offset.h`
- Purpose: register offset map for `mp_11_5_0`. It defines `mm...` offsets and matching `..._BASE_IDX` constants for MP0/MP1 SMN-decoded registers.
- Important symbols: `mmMP0_SMN_C2PMSG_32..103` occupy a contiguous range `0x0060..0x00a7`; `mmMP0_SMN_IH_CREDIT/SW_INT/SW_INT_CTRL` follow at `0x00c1..0x00c3`. `mmMP1_SMN_C2PMSG_32..127` occupy `0x0260..0x02bf`, followed by `IH_*`, `FPS_CNT`, and `EXT_SCRATCH0..7`.
- Dependencies/configuration: this header supplies addresses only; callers need the corresponding mask header for field extraction. Every visible `BASE_IDX` is `0`, so no alternate index space is modeled here.
- Integration role: this is the address layer used by low-level driver code to issue reads/writes to firmware mailboxes, interrupt-credit registers, performance counter state, and MP1 scratch space.
- Risks: MP0 and MP1 are asymmetric here: MP1 exposes `C2PMSG_104..127`, `FPS_CNT`, and `EXT_SCRATCH*`, while MP0 does not. Code that assumes both blocks have identical register inventories would be wrong.
- Study notes: the contiguous mailbox ranges are amenable to loops/table-driven access. The address-block comments show two distinct SMN regions only; no public/CRU block offsets are defined in this file.
