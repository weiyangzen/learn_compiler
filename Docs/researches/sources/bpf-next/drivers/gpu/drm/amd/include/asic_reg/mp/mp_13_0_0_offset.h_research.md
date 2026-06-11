# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_0_offset.h

Source group: `group-001503-6feb3dbd22fa`
Grouped report: `Docs/researches/groups/group-001503-6feb3dbd22fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_0_offset.h`
Purpose: register-offset map for MP/SMU IP version `13.0.0`. It defines `reg...` offsets and corresponding `BASE_IDX` constants, but no field masks.

Important symbols/configuration: `mp_SmuMp0_SmnDec` maps `regMP0_SMN_C2PMSG_32..103` at `0x0060..0x00a7` plus `IH_CREDIT`, `IH_SW_INT`, and `IH_SW_INT_CTRL` at `0x00c1..0x00c3`. `mp_SmuMp1_SmnDec` is larger: `regMP1_SMN_C2PMSG_32..127` at `0x0260..0x02bf`, then `IH_*`, `FPS_CNT`, `PUB_CTRL`, and many `EXT_SCRATCH*` registers at `0x0340..0x035f`; visible numbering skips `EXT_SCRATCH9`. `regMP1_FIRMWARE_FLAGS` and `regMPIO_FIRMWARE_FLAGS` both resolve to `0xbee009`. All visible `BASE_IDX` values are `0`.

Dependencies/integration role: this file supplies raw offsets that driver code combines with matching field-mask headers for bit extraction/insertion. The address-block split shows multiple hardware windows for the same subsystem, including SMN-decode and public CRU-decode views.

Risks: this is pure numeric configuration, so correctness depends entirely on selecting the right generation-specific header. The `13.0.0` layout is materially different from nearby versions in this prompt, especially on how much mailbox space MP1 exposes and which auxiliary registers exist. The duplicate `0xbee009` firmware-flag offsets across MP1 and MPIO mean caller context matters.

Study notes: treat `C2PMSG_*` as contiguous mailbox regions, and remember that this header alone is insufficient for bitfield work. The visible omission of `EXT_SCRATCH9` is worth preserving as-is rather than “fixing” by assumption.
