## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`

This chunk is a generated bitfield-definition header for AMD DCN 3.0 display hardware. It contains only `#define` constants, pairing `__SHIFT` and `_MASK` names for MMIO register fields. The visible portion covers late `DP4_*` fields, then several `addressBlock`s for `VPG5`, `AFMT5`, `DME5`, `DIG5`, `DP5`, and shared `DCIO/UNIPHY/LVTMA` blocks. There is no executable logic here; its purpose is to provide the canonical packing/unpacking metadata used by lower-level register programming code.

Important symbol groups:
- `DP4_*` / `DP5_*`: DisplayPort transport and sideband control, including MSO (`DP*_DP_MSO_CNTL*`), DSC (`DP*_DP_DSC_*`), secondary data packet enable/send state (`DP*_DP_SEC_CNTL*`, `DP*_DP_GSP*_CNTL`), double-buffer handshakes (`DP*_DP_DB_CNTL`), metadata transmission, ALPM, and DP PHY training/CRC/FEC/MSE timing on `DP5`.
- `VPG5_*`: video packet generator controls for generic packets, MPEG/ISRC data, frame/immediate updates, lock/conflict status, and memory power state.
- `AFMT5_*`: audio formatter state for HDMI/DP audio packets, IEC 60958 channel-status fields, audio infoframes, CRC/test ramp controls, and AFMT memory power.
- `DME5_*`: metadata engine enable, stream type, requestor ID, double-buffer status, and memory-power control.
- `DIG5_*`: digital encoder front-end/back-end, HDMI packet generation, generic packet scheduling, ACR, FIFO/test patterns, lane enable, TMDS pattern/balancer controls, and AFMT clock gating.
- `DC_*`, `UNIPHY*_*`, `LVTMA_*`: shared clock muxing, PHY link/xbar routing, write-command delays, pin straps, and LVTM power sequencing.

Dependencies and integration role:
- The header depends only on the C preprocessor, but semantically it is tightly coupled to companion register-offset/address headers and the display driver’s register access helpers, which combine these masks/shifts with raw register reads/writes.
- The `addressBlock:` comments show hardware sub-block ownership, which is useful when mapping a register field back to packet generation, audio formatting, DP transport, PHY, or panel-power code.
- The replicated naming across instances (`DP4` vs `DP5`, `DIG5`, `VPG5`, `AFMT5`) indicates instance-specific register programming rather than shared runtime abstractions.

Risks:
- This is ABI-like hardware interface data: any incorrect mask/shift silently misprograms hardware.
- The heavy repetition across instances and packet types makes copy/paste or generation errors hard to spot during review.
- Many fields encode handshake/pending/ack semantics (`*_PENDING`, `*_TAKEN_CLR`, `*_SEND_PENDING`, `*_DEADLINE_MISSED`); misuse in driver code can cause racey update timing bugs.
- The chunk is partial: it starts mid-definition and ends mid-`LVTMA_PWRSEQ_DELAY2`, so conclusions should stay limited to the visible register families.

Study notes:
- Read by subsystem: `DP*` for link/video transport, `DIG*` for encoder/HDMI/TMDS, `AFMT*` for audio packetization, `VPG*` for generic info packets, `DME*` for metadata, `UNIPHY*` for output PHY routing.
- The naming convention is consistent: `BLOCK__FIELD__SHIFT` gives bit position; `BLOCK__FIELD_MASK` gives packed field width.
- For reverse-mapping driver code, search for register base names first (`DP5_DP_DPHY_*`, `DIG5_HDMI_*`, `AFMT5_AFMT_*`) rather than individual field names.
