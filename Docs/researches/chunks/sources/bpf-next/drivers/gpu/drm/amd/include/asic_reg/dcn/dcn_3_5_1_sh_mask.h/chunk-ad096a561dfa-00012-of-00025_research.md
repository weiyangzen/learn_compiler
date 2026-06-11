## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

Partial generated-style AMD DCN 3.5.1 register bitfield header. This chunk contains only preprocessor constants, mostly `__SHIFT` and `_MASK` pairs for display I/O, HPD, AUX, perfmon, and VPG registers. It is hardware ABI-facing source: these values define how driver code packs, masks, reads, writes, and acknowledges fields in MMIO registers.

Important symbol groups visible:

- `DC_I2C_READ_REQUEST_INTERRUPT__...`: DDC read-request interrupt status, mask, ack, and interrupt type bits for DDC2-DDC6 and VGA DDC.
- `DIO_SCRATCH0` through `DIO_SCRATCH7`: full-width 32-bit scratch register masks.
- `DIO_DP_ALPM_WAKEUP_INTERRUPT_STATUS`, `DIO_MEM_PWR_STATUS`, `DIO_MEM_PWR_CTRL`, `DIO_MEM_PWR_CTRL2`, `DIO_POWER_MANAGEMENT_CNTL`: DIO wake, memory power, light sleep, and power-management controls.
- `DIO_LINK[A-F]_CNTL`: link encoder selection fields, including `ENC_TYPE_SEL`, `HPO_HDMI_ENC_SEL`, and `HPO_DP_ENC_SEL`.
- `HPD0` through `HPD4`: hot-plug-detect status, interrupt control, enable/timer control, fast-train delay, and toggle filter delay fields.
- `DC_PERFMON16_*`: performance counter configuration, state, interrupt, high/low counter value, and perfmon control fields.
- `DP_AUX0` through `DP_AUX4`: repeated AUX channel register layouts covering enable/reset, SW transactions, arbitration, interrupt control, SW/LS/GTC status, data windows, DPHY TX/RX controls/status, GTC sync control/error/status, and AUX PHY wake control.
- `VPG0_*`: Video Packet Generator generic packet access/data, frame/immediate update control, status, memory power, ISRC data, and MPEG info fields. The chunk ends mid-`VPG0_VPG_MPEG_INFO1`.

Dependencies are implicit C preprocessor use only. Consumers elsewhere likely include this header alongside matching register offset headers and use these constants with AMD display register helper macros. There are no functions, types, includes, or local logic in the visible chunk.

Integration role: this file maps DCN 3.5.1 hardware register bit positions to C constants. Correctness is critical for display link training, AUX/DDC transactions, hotplug handling, power management, perf counters, and packet metadata programming. The repeated AUX and HPD blocks suggest common driver logic can be parameterized by instance while still using instance-specific register names.

Risks and caveats:

- Any incorrect mask/shift silently writes the wrong hardware bits; failures may appear as display hotplug, AUX/I2C, link training, or power-state bugs.
- Several fields intentionally alias the same bit, e.g. `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ`, so automated deduplication or renaming could break semantic readability.
- Names like `..._MASK_MASK` are awkward but meaningful generated names for fields named `MASK`; do not “clean up” manually.
- The chunk begins and ends mid-file, so include guards, generation comments, and neighboring register families are not visible.
- Repeated `DP_AUXn` definitions are highly regular; copy/paste or generator drift between instances would be worth checking against hardware source data, not by hand edits.

Study notes: treat this as generated register ABI data, not application logic. Read it by subsystem prefix: `DIO_` for display I/O control, `HPD` for connector hotplug, `DP_AUX` for DisplayPort AUX sideband communication, `DC_PERFMON` for counters, and `VPG` for packet generation. When tracing driver behavior, pair each `_MASK` with its matching `__SHIFT` and verify whether fields are status, write-1-to-ack, enable, pending, or data payload fields before modifying register writes.
