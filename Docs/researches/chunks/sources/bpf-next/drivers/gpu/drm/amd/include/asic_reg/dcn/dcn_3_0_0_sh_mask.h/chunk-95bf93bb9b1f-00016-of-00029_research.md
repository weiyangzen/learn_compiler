## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`

This chunk is a generated bitfield-definition header for DCN 3.0 display hardware registers. It does not implement logic; it provides `*_SHIFT` and `*_MASK` macros that driver code uses to pack/unpack MMIO register fields. The visible span covers several display-output blocks: DP AUX engines (`DP_AUX2` tail, then `DP_AUX3`/`4`/`5`), video packet generator (`VPG0`), audio formatter (`AFMT0`), metadata engine (`DME0`), digital frontend/backend + HDMI/TMDS (`DIG0`), and the start of DisplayPort link/video/secondary-data controls (`DP0`).

Important symbols/configuration visible here:
- `DP_AUX{3,4,5}_AUX_*`: repeated per-AUX-port register fields for AUX control, SW/LS transactions, arbitration, PHY timing, GTC sync, and wake control. Common status/error bits include timeout, HPD disconnect, overflow, invalid start/stop, reply byte count, and GTC sync lock/error state.
- `VPG0_VPG_*`: generic packet RAM access, frame/immediate update triggers, lock/conflict status, ISRC/MPEG packet payload fields, and power gating.
- `AFMT0_AFMT_*`: HDMI/DP audio packet formatting, audio infoframe fields, IEC 60958 channel-status words, CRC/test-ramp support, source select, and AFMT memory power state.
- `DME0_DME_*`: metadata engine enablement, requestor/stream selection, double-buffer pending/taken state, and memory power control.
- `DIG0_*`: digital frontend/backend enable/source routing, output CRC/test patterns/FIFO status, HDMI metadata/audio/infoframe/generic-packet scheduling, ACR values, TMDS control characters, lane enables, and forced disable.
- `DP0_DP_*`: DP link/video stream state, pixel format/MSA fields, M/N timing, framing, DPHY training/scrambler/PRBS/CRC/FEC control, fast training, and secondary-data packet enables/framing.

Dependencies and integration role:
- These macros depend on separate register-address headers and register access helpers elsewhere in the AMD DRM stack; by themselves they only describe field layout.
- The repeated naming by block (`DP_AUX3_...`, `DIG0_...`, `DP0_...`) suggests integration with per-instance register programming tables where code selects a base register and then applies these masks/shifts.
- The header is ABI/tooling-relevant because any mismatch in field definitions directly changes how the kernel programs display hardware.

Risks and gotchas:
- This file appears machine-generated and heavily repetitive; manual edits would be high-risk and likely overwritten.
- Correct use requires pairing `*_SHIFT` with `*_MASK`; using one without the other can silently corrupt adjacent fields.
- Several fields are status/ack or pending/taken bits with write-1-to-clear style semantics implied by names like `*_ACK`, `*_CLR`, `*_TAKEN_CLR`; misuse could cause lost interrupts or stale state.
- Some aliases intentionally share bit positions, e.g. `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ`, so readers must rely on access context rather than assuming unique semantics per macro name.
- Port replication (`AUX3`/`4`/`5`) increases copy/paste risk in consumers if the wrong instance macro set is referenced.
- The chunk is partial and ends mid-definition at `DP0_DP_SEC_TIMESTAMP`, so any study of DP secondary-audio/timestamp programming needs the following chunk too.

Study notes:
- Read this as a hardware map, not business logic: first identify the block prefix, then the register, then the field.
- For bring-up/debug, the most operationally useful fields here are transaction status/error bits (`AUX_*_STATUS`), lock/pending bits (`VPG`, `DME`, HDMI DB), FIFO/overflow flags (`DIG0_DIG_FIFO_STATUS`, `AFMT0_AFMT_STATUS`), and DP training/CRC/FEC state (`DP0_DP_DPHY_*`).
- The header shows how DCN 3.0 groups the output pipeline: AUX sideband transport, packet/audio formatting, digital encoding/TMDS/HDMI, then DP link-layer control.
