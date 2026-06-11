## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`

Partial auto-generated register-field mask header for AMD DCN 2.0 display hardware. This chunk is entirely preprocessor definitions of `__SHIFT` and `__MASK` constants, grouped by `addressBlock` comments. Its purpose is to give low-level driver code the bit positions and masks needed to pack/unpack MMIO register fields without hardcoding literals in runtime code.

Important visible symbol groups:
- `DMCUB_*`: DMCUB interrupt, fault, security, mailbox, timer, scratch, control, GPINT, and memory power fields. Notable areas are inbox/outbox base/size/rptr/wptr registers, `DMCUB_SEC_CNTL`, `DMCUB_CNTL`, and fault-address registers.
- `MCIF_WB2_*`: writeback buffer manager controls/status, per-buffer Y/C addresses, pitches, resolutions, QoS/watermark, VCE/SW lock and interrupt signaling, and power/state coordination.
- `XFCP[0-5]_*` plus common `XFC_*` / `MMHUBBUB_XFC_*`: per-instance crossfire/compression/XBUF control, addressing, pitch/size, VM init, GPU write/QoS control, monitoring counters, and memory power controls.
- `DPP_TOP4_*`, `CNVC_CFG4_*`, `CNVC_CUR4_*`, `DSCL4_*`, `CM4_*`: DPP instance 4 display-pipeline programming for top-level clock/reset/CRC, format conversion, cursor, scaler, line-buffer/obuf power, color matrix/gamut, DGAM/BLNDGAM/SHAPER LUT programming, HDR multiplier, and coefficient format control.

Dependencies and integration role:
- This header has no executable logic; it depends on other code providing register addresses and read/modify/write helpers.
- The instance suffixes (`WB2`, `XFCP0..5`, `DPP_TOP4`, `CNVC_CFG4`, `DSCL4`, `CM4`) indicate it is consumed by hardware-specific display driver paths that target exact DCN blocks and instances.
- The `addressBlock` comments are the main structural map in this chunk and likely correspond to register-base definitions elsewhere.

Risks:
- No type safety or semantic validation: callers must combine masks/shifts correctly and target the right register instance.
- Very high copy/paste confusion risk because many blocks repeat the same field layout with only instance numbers changed.
- Fault/security/power fields such as `DMCUB_SEC_CNTL`, `DMCUB_MEM_PWR_CNTL`, `DSCL4_*_MEM_PWR_*`, and `CM4_CM_MEM_PWR_*` are especially sensitive; bad programming can hang or misconfigure hardware.
- LUT region programming macros (`CM4_CM_*GAM*`, `CM4_CM_SHAPER_*`) are dense and repetitive; off-by-one or wrong-region selection bugs are easy.
- This is only a partial view of the file; any conclusions should stay limited to the visible register groups.

Study notes:
- Read by `addressBlock`, not alphabetically; each block maps to a hardware subunit.
- For any field, pair `FOO__BAR__SHIFT` with `FOO__BAR_MASK`; the naming pattern is consistent.
- Instance number matters more than field name similarity: `DPP_TOP4_*` and `CNVC_CFG4_*` are specific to pipeline 4, while `XFCP0..5_*` are per-XFC endpoints.
- The large `CM4_*` region shows how display color hardware is parameterized: control register, LUT index/data, per-channel region tables, then memory-power controls.
