# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_12_0_0_sh_mask.h

Source group: `group-001503-6feb3dbd22fa`
Grouped report: `Docs/researches/groups/group-001503-6feb3dbd22fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_12_0_0_sh_mask.h`
Purpose: auto-generated bitfield definitions for AMD MP/SMU-related registers in IP version `12.0.0`. It does not define register addresses, only per-field `__SHIFT` and `__MASK` constants.

Important symbols/configuration: `MP0_SMN_C2PMSG_32..103` and `MP1_SMN_C2PMSG_32..103` are plain 32-bit payload registers (`CONTENT_MASK = 0xFFFFFFFF`). Interrupt-related fields are more structured: `*_IH_CREDIT` exposes `CREDIT_VALUE` in bits `0..1` and `CLIENT_ID` in bits `16..23`; `*_IH_SW_INT` exposes an 8-bit `ID` plus `VALID` at bit `8`; `MP0_IH_SW_INT_CTRL` and `MP1_IH_SW_INT_CTRL` expose `INT_MASK` and `INT_ACK`. `MP1_FIRMWARE_FLAGS` exposes `INTERRUPTS_ENABLED`, `MP1_P2CMSG_*`/`MP1_P2CMSG_INTEN`/`MP1_P2CMSG_INTSTS` define a small host/firmware mailbox and interrupt-status view, and `MP1_FPS_CNT` is a full-width counter.

Dependencies/integration role: this header is meant to be consumed with a matching offset header and low-level MMIO/SMN access code. The `addressBlock` comments partition multiple hardware views: `mp_SmuMp0_SmnDec`, `mp_SmuMp1_SmnDec`, `mp_SmuMp0Pub_CruDec`, and `mp_SmuMp1Pub_CruDec`.

Risks: the file is highly repetitive and version-specific, so the main failure mode is using the wrong ASIC-version header. Several registers exist in both SMN and public address blocks with similar names but distinct prefixes, which makes copy/paste mistakes easy. Reserved bits should stay untouched because only explicit field masks are declared.

Study notes: naming is uniform: `<REGISTER>__<FIELD>__SHIFT/MASK`. Most message registers are opaque 32-bit mailboxes, while only interrupt/control/status registers carry meaningful subfield structure.
