## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`

This chunk is a hardware register bitfield header for AMD DCN 3.5 display hardware. It defines preprocessor constants for register field shifts and masks, used by AMDGPU/DC display code to read, write, and compose MMIO register values without hard-coded bit positions.

Important visible symbol groups:

- `DC_I2C_READ_REQUEST_INTERRUPT__...`: DDC/I2C read-request interrupt status, mask, ack, enable, and interrupt type fields for DDC1-6 and DDCVGA.
- `DIO_SCRATCH0` through `DIO_SCRATCH7`: full 32-bit scratch register masks.
- `DIO_DP_ALPM_WAKEUP_INTERRUPT_STATUS__...`: DisplayPort ALPM wake interrupt status bits for DIGA-DIGG.
- `DIO_MEM_PWR_STATUS`, `DIO_MEM_PWR_CTRL`, `DIO_MEM_PWR_CTRL2`: memory power state and light-sleep controls for I2C and DP links A-G.
- `DIO_LINK[A-F]_CNTL__...`: encoder type and HPO HDMI/DP encoder selection fields.
- `HPD0` through `HPD4` groups: hot-plug-detect interrupt status/control, HPD enable/timers, fast-train control, and toggle-filter timing fields.
- `DC_PERFMON16_*`: performance monitor counter selection, state, interrupt, count-value, high/low readout, and run/clock control fields.
- `DP_AUX0` through `DP_AUX4` groups: AUX channel control, software transaction control/status/data, link-service status/data, arbitration, interrupts, DPHY TX/RX timing/status, GTC sync control/error/status, and AUX PHY wake controls.
- `VPG0_*`: video packet generator generic packet data access, frame/immediate update control, generic status, memory power, and ISRC data access fields.

Dependencies are purely C preprocessor-level. This file depends on consumers pairing these `_SHIFT` and `_MASK` macros with matching register address definitions, likely from adjacent DCN 3.5 register headers. The visible code has no functions, structs, includes, or runtime logic.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Driver code uses these constants to preserve exact register layouts when programming display links, AUX/DDC transactions, hotplug interrupts, power management, perf counters, and packet generation. Incorrect values can cause display bring-up failures, broken HPD handling, AUX/I2C communication errors, bad power-state transitions, or unreadable performance counters.

Risks and quirks:

- The file is likely generated from hardware register specs; manual edits are high risk.
- Repeated AUX blocks are structurally identical across `DP_AUX0`-`DP_AUX4`, so copy/paste or generation drift would be hard to notice.
- Some names intentionally alias the same bit, e.g. `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ` share shift/mask values.
- There are suspicious-looking duplicate macro names in interrupt-control groups where a `_MASK__SHIFT` field name is itself followed later by a `_MASK_MASK` macro. This appears to reflect a hardware field named `...INT_MASK`, not necessarily an error.
- The chunk begins and ends mid-file, so surrounding include guards, license, register address companions, and later VPG definitions are not visible.

Study notes: read these macros as `{REGISTER}__{FIELD}__SHIFT` and `{REGISTER}__{FIELD}_MASK`. A consumer typically extracts a field with `(value & MASK) >> SHIFT` and writes with `(field << SHIFT) & MASK`. The main conceptual areas in this chunk are DIO/HPD link management, AUX sideband communication, performance monitoring, and VPG packet programming.
