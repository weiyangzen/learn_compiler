## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`

This chunk is a generated AMD DCN 3.1.4 register field header. It defines preprocessor constants for register bit shifts and masks, used by DRM AMD display code to compose, extract, and acknowledge hardware register fields without hard-coded bit arithmetic at call sites.

Important symbol families visible here:

- `DC_PERFMON15_*` and `DC_PERFMON16_*`: display core performance monitor fields for counter selection, counter state, interrupt status/ack, count high/low values, run-enable start/stop selection, and control bits such as `PERFCOUNTER_INT_EN`, `PERFCOUNTER_ACTIVE`, and `PERFMON_CLK_ENABLE`.
- `DC_I2C_*`: display I2C/DDC controller fields for software transactions, arbitration, interrupt control, status, EDID detection, DDC speed/setup, transaction descriptors, and indexed data access.
- `DIO_*`: display I/O miscellaneous control fields, including scratch registers, DisplayPort ALPM wake interrupt status, memory power state/control, clock gating controls, soft reset bits, HDMI RX status timer control, generic interrupt message/clear, and link encoder selection.
- `HPD0_*` through `HPD4_*`: hot-plug-detect register fields for interrupt status/control, HPD enable/timers, fast-train delays, AUX transmit on connect, and toggle filtering.
- `DP_AUX0_*` through partial `DP_AUX3_*`: DisplayPort AUX channel control, arbitration, interrupt handling, software/link-service status/data windows, DPHY timing/status, GTC sync control/error/status, and PHY wake control.

Dependencies are implicit C preprocessor use only: the file provides `#define` constants and has no functions, structs, includes, or runtime logic in this visible slice. Consumers are expected to combine matching `__SHIFT` and `_MASK` constants with register read/modify/write helpers elsewhere in the AMDGPU DC display stack.

Integration-wise, this is ABI/binary-tooling-relevant hardware metadata: the numeric values encode the DCN 3.1.4 MMIO register layout. Driver code depends on these constants matching silicon documentation exactly. Repeated instances such as `DP_AUX0`, `DP_AUX1`, and `DP_AUX2` share identical field layouts with channel-specific prefixes, allowing common code patterns to be specialized by register block.

Risks and caveats:

- This chunk begins mid-definition: the first visible line lacks a `#define`, so the surrounding file context is incomplete.
- Several names contain doubled suffixes such as `*_MASK_MASK`, representing a field literally named `MASK`; these are easy to confuse with the macro’s mask suffix.
- Some aliases share the same shift/mask, e.g. `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ`, likely reflecting alternate hardware documentation names. Callers must preserve intended semantic naming.
- All constants use `L` integer suffixes; consumers should avoid sign-extension assumptions when values like `0x80000000L` are used on platforms where `long` width differs.
- Because this is hardware layout data, “cleanup” refactors are risky unless generated from the same authoritative register database.

Study notes: read each macro as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. For programming a field, shift the value by `__SHIFT` and constrain it with `_MASK`; for reading, mask first and shift down. The visible blocks are organized by `addressBlock` comments, which is the main navigation structure for mapping display subsystems: I2C/DDC, DIO misc, HPD, DC perfmon, and DP AUX.
