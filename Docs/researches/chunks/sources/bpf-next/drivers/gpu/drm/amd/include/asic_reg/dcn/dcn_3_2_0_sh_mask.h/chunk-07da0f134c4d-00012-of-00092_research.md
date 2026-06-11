## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

Partial view of a generated AMD DCN 3.2 register shift/mask header. This chunk defines C preprocessor constants for bitfield positions (`__SHIFT`) and masks (`_MASK`) used to program display controller hardware registers. It contains no functions, types, control flow, or runtime logic.

Important register groups visible here:

- `HPD0` through `HPD4`: hot-plug-detect status/control fields, including interrupt ack/enable/polarity, delayed sense, RX interrupt status, connection timers, HPD enable, fast training delay/enable, and toggle filtering.
- `DP0` and beginning of `DP1`: DisplayPort link, stream, DPHY, secondary data packet, MST/MSE, DSC, ALPM, metadata, CRC, timing, and double-buffer control fields.
- `DIG0`: digital front-end/back-end and HDMI/TMDS packet/control fields, including source selection, FIFO control, HDMI metadata/infoframe/generic packet scheduling, ACR values, TMDS test/control patterns, audio clocking, and forced disable.

Dependencies are implicit: downstream AMDGPU/DC display code will include this header alongside address headers and register access helpers that combine register addresses with these shifts/masks. The naming convention is machine-oriented and stable: `BLOCK_REGISTER__FIELD__SHIFT` and `BLOCK_REGISTER__FIELD_MASK`.

Integration role: this file is ABI/hardware-interface relevant. These constants encode the hardware register layout for DCN 3.2. Driver code likely uses them through macro helpers to read, update, and poll specific fields without hardcoding bit arithmetic at call sites.

Risks:

- Any incorrect mask or shift can silently program the wrong hardware bits, causing display link failures, bad HPD behavior, broken HDMI/DP packet timing, or power-management issues.
- Repeated register layouts across instances (`HPD0`-`HPD4`, `DP0`/`DP1`) make copy/paste or generation errors hard to spot manually.
- Some names include doubled suffixes such as `*_MASK_MASK`, reflecting fields named `*_MASK`; this is expected but easy to misuse.
- This chunk begins and ends mid-file, so include guards, address definitions, and later repeated blocks are not visible.

Study notes: treat this as generated hardware metadata, not hand-authored driver logic. When tracing behavior, search for these macro names in DCN link encoder, HPD, HDMI, DP, MST, DSC, and ALPM code to see which fields are actually programmed. Cross-check changes against vendor register specifications or generator input rather than editing values directly.
