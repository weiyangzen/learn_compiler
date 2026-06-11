# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_8_offset.h

Source group: `group-001505-a830b96f16ac`
Grouped report: `Docs/researches/groups/group-001505-a830b96f16ac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_8_offset.h`
- Purpose: offset header for MP/SMU revision `13.0.8`, same style as `13.0.6` but with a smaller visible register set.
- Important symbols:
  - MP0 mailbox block: `regMP0_SMN_C2PMSG_32`..`103` plus `IH_CREDIT`, `IH_SW_INT`, `IH_SW_INT_CTRL`.
  - MP1 mailbox block: `regMP1_SMN_C2PMSG_32`..`127`, `IH_*`, `FPS_CNT`, and only `EXT_SCRATCH0`..`7`.
  - `regMP1_FIRMWARE_FLAGS` exists in a public block, but at `0xbee009` rather than the `13.0.6` value.
  - `regMP1_SMN_PUB_CTRL` and the larger scratch-bank range from `13.0.6` are not present in this chunk.
- Dependencies: meant to be used with `mp_13_0_8_sh_mask.h` and whatever MP access helpers the DRM AMD codebase provides.
- Integration role: version-specific ABI constants for code targeting the `13.0.8` MP hardware layout.
- Risks:
  - Similar names across `13.0.6` and `13.0.8` hide real differences: firmware-flags address changed, visible scratch range shrank, and `PUB_CTRL` is absent.
  - Consumers must not infer contiguous feature support from older revision headers.
- Study notes: this file is best read as an evolutionary variant of `13.0.6`; the main research value is in what disappeared or moved.
