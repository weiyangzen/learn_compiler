# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_15_0_8_sh_mask.h

Source group: `group-001507-bc5b20544b1e`
Grouped report: `Docs/researches/groups/group-001507-bc5b20544b1e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_15_0_8_sh_mask.h`
Purpose: bitfield metadata companion to the 15.0.8 offset header. It defines `__SHIFT` and `*_MASK` macros for decoding/encoding register contents.

Important symbols/configuration:
- `MP1_SMN_C2PMSG_*__CONTENT`: message registers are modeled as full 32-bit payloads.
- `MP1_SMN_IH_CREDIT`: splits into `CREDIT_VALUE` and `CLIENT_ID`.
- `MP1_SMN_IH_SW_INT` / `_CTRL`: software interrupt ID/valid and mask/ack control.
- `MP1_SMN_PUB_CTRL__LX3_RESET`: single-bit control.
- `MP1_SMN_EXT_SCRATCH*__DATA`: full-width scratch payloads.
- Firmware flag registers across MPRAS/MPIFOE/MP1/MPIO all expose the same visible layout: `INTERRUPTS_ENABLED` bit plus reserved remainder.

Dependencies/integration role:
- Depends on the symbolic offsets from `mp_15_0_8_offset.h`; callers typically combine both headers with register read/write helpers.
- Encodes the stable field layout expected by firmware-facing driver code.

Risks:
- Coverage is visibly uneven: MP1 `C2PMSG` masks stop at `127` while the offset header continues to `175`; MPASP coverage is even sparser in this excerpt, with only `C2PMSG_81` plus interrupt fields defined.
- Because most message/scratch registers are full-width payloads, semantic meaning must come from external protocol code, not this header.
- Reserved-bit fields (`*_FIRMWARE_FLAGS__RESERVED`) should not be written casually.

Study notes:
- The interesting nontrivial fields are the interrupt and firmware-flag registers; most other macros are simple 32-bit passthrough definitions.
- Newer naming uses `reg...` in offsets but drops that prefix in mask names.
