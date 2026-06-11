## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_12_0_0_sh_mask.h`
Purpose: auto-generated bitfield definitions for AMD MP/SMU-related registers in IP version `12.0.0`. It does not define register addresses, only per-field `__SHIFT` and `__MASK` constants.

Important symbols/configuration: `MP0_SMN_C2PMSG_32..103` and `MP1_SMN_C2PMSG_32..103` are plain 32-bit payload registers (`CONTENT_MASK = 0xFFFFFFFF`). Interrupt-related fields are more structured: `*_IH_CREDIT` exposes `CREDIT_VALUE` in bits `0..1` and `CLIENT_ID` in bits `16..23`; `*_IH_SW_INT` exposes an 8-bit `ID` plus `VALID` at bit `8`; `MP0_IH_SW_INT_CTRL` and `MP1_IH_SW_INT_CTRL` expose `INT_MASK` and `INT_ACK`. `MP1_FIRMWARE_FLAGS` exposes `INTERRUPTS_ENABLED`, `MP1_P2CMSG_*`/`MP1_P2CMSG_INTEN`/`MP1_P2CMSG_INTSTS` define a small host/firmware mailbox and interrupt-status view, and `MP1_FPS_CNT` is a full-width counter.

Dependencies/integration role: this header is meant to be consumed with a matching offset header and low-level MMIO/SMN access code. The `addressBlock` comments partition multiple hardware views: `mp_SmuMp0_SmnDec`, `mp_SmuMp1_SmnDec`, `mp_SmuMp0Pub_CruDec`, and `mp_SmuMp1Pub_CruDec`.

Risks: the file is highly repetitive and version-specific, so the main failure mode is using the wrong ASIC-version header. Several registers exist in both SMN and public address blocks with similar names but distinct prefixes, which makes copy/paste mistakes easy. Reserved bits should stay untouched because only explicit field masks are declared.

Study notes: naming is uniform: `<REGISTER>__<FIELD>__SHIFT/MASK`. Most message registers are opaque 32-bit mailboxes, while only interrupt/control/status registers carry meaningful subfield structure.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_0_offset.h`
Purpose: register-offset map for MP/SMU IP version `13.0.0`. It defines `reg...` offsets and corresponding `BASE_IDX` constants, but no field masks.

Important symbols/configuration: `mp_SmuMp0_SmnDec` maps `regMP0_SMN_C2PMSG_32..103` at `0x0060..0x00a7` plus `IH_CREDIT`, `IH_SW_INT`, and `IH_SW_INT_CTRL` at `0x00c1..0x00c3`. `mp_SmuMp1_SmnDec` is larger: `regMP1_SMN_C2PMSG_32..127` at `0x0260..0x02bf`, then `IH_*`, `FPS_CNT`, `PUB_CTRL`, and many `EXT_SCRATCH*` registers at `0x0340..0x035f`; visible numbering skips `EXT_SCRATCH9`. `regMP1_FIRMWARE_FLAGS` and `regMPIO_FIRMWARE_FLAGS` both resolve to `0xbee009`. All visible `BASE_IDX` values are `0`.

Dependencies/integration role: this file supplies raw offsets that driver code combines with matching field-mask headers for bit extraction/insertion. The address-block split shows multiple hardware windows for the same subsystem, including SMN-decode and public CRU-decode views.

Risks: this is pure numeric configuration, so correctness depends entirely on selecting the right generation-specific header. The `13.0.0` layout is materially different from nearby versions in this prompt, especially on how much mailbox space MP1 exposes and which auxiliary registers exist. The duplicate `0xbee009` firmware-flag offsets across MP1 and MPIO mean caller context matters.

Study notes: treat `C2PMSG_*` as contiguous mailbox regions, and remember that this header alone is insufficient for bitfield work. The visible omission of `EXT_SCRATCH9` is worth preserving as-is rather than “fixing” by assumption.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_0_sh_mask.h`
Purpose: field-mask companion for MP/SMU IP version `13.0.0`. It defines bit positions and masks for the registers whose offsets live in the matching `mp_13_0_0_offset.h`.

Important symbols/configuration: `MP0_SMN_C2PMSG_32..103` and `MP1_SMN_C2PMSG_32..127` are all full-width `CONTENT` payloads. Structured control registers include `*_IH_CREDIT`, `*_IH_SW_INT`, and `*_IH_SW_INT_CTRL` with the same layout pattern as the `12.0.0` file. `MP1_SMN_FPS_CNT` is a full-width counter. `MP1_SMN_PUB_CTRL` has a single visible `LX3_RESET` bit. `MP1_SMN_EXT_SCRATCH0..31` entries expose full-width `DATA` fields for firmware scratch space; the visible set again omits `EXT_SCRATCH9`. `MP1_FIRMWARE_FLAGS` and `MPIO_FIRMWARE_FLAGS` both define `INTERRUPTS_ENABLED` plus a `RESERVED` remainder mask.

Dependencies/integration role: used by low-level AMDGPU register access code alongside the offset header for the same IP version. The split between `mp_SmuMp0_SmnDec`, `mp_SmuMp1_SmnDec`, `mp_SmuMp1Pub_CruDec`, and `mp_SmuMpIOPub_CruDec` makes the access path explicit.

Risks: there is no type safety; callers must manually mask and shift correctly. Because many registers are simple 32-bit payloads, it is easy to over-assume semantics that are not encoded here. Cross-version reuse is especially dangerous because `13.0.0` visibly adds fields and ranges not present in other variants.

Study notes: this header’s value is mostly in the smaller set of control/status registers; the mailbox and scratch registers are intentionally opaque. `MP1_FIRMWARE_FLAGS` and `MPIO_FIRMWARE_FLAGS` share the same visible layout even though they belong to different address blocks.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_2_offset.h`
Purpose: register-offset definitions for MP/SMU IP version `13.0.2`. This is another numeric map header, with a layout that differs noticeably from `13.0.0`.

Important symbols/configuration: `mp_SmuMp0_SmnDec` is expanded here, exposing `regMP0_SMN_C2PMSG_32..127` at `0x0060..0x00bf` plus `IH_CREDIT`, `IH_SW_INT`, and `IH_SW_INT_CTRL`. `regMP1_FIRMWARE_FLAGS` remains at `0xbee009`. `mp_SmuMp1_SmnDec` is smaller than in `13.0.0`: it exposes `regMP1_SMN_C2PMSG_32..103`, `IH_*`, `FPS_CNT`, and only `EXT_SCRATCH0..7` in the visible excerpt. All visible `BASE_IDX` values are `0`.

Dependencies/integration role: this file is the offset layer for one specific hardware stepping. It would be used by code that selects register layouts by IP version, then combines offsets with separate field-mask definitions.

Risks: the biggest hazard is assuming `13.0.0` and `13.0.2` are interchangeable. In this prompt alone, mailbox ranges move between MP0 and MP1, and the auxiliary register surface for MP1 is reduced. Any driver logic hardcoded to the wrong variant would read or write different hardware locations.

Study notes: compared with `13.0.0`, this file makes MP0 the larger mailbox block and trims MP1’s visible scratch area. Since only offsets are present here, field semantics must come from a separate mask header, not from this file itself.
