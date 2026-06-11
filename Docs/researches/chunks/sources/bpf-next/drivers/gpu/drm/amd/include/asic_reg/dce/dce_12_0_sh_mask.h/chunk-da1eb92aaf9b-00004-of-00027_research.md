## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`

This chunk is a hardware bitfield map for AMD DCE 12.0 display registers. It defines `__SHIFT` and `__MASK` macros only; there is no executable logic. The visible content is ABI-critical because these constants encode exact MMIO register layouts that display-driver code must match bit-for-bit.

Important symbol groups visible here:
- `DC_I2C_*` and `GENERIC_I2C_*`: software/hardware I2C control, arbitration, interrupt, status, transaction, data, DDC port setup/speed, EDID detect, and read-request interrupt fields. Repeated blocks for `DDC1..DDC6` and `DDCVGA` show per-port replication.
- `DISP_INTERRUPT_STATUS` through `DISP_INTERRUPT_STATUS_CONTINUE11`: a long chained interrupt bitmap namespace covering per-pipe vblank/vline/snapshot, HPD/AUX/DP training, perfmon counters, range-timing updates, writeback/CWB, and XDMA flip-timeout events. The `*_CONTINUE*` naming indicates the interrupt space is spread across multiple 32-bit registers.
- `DCO_*`, `DCIO_*`, `DIG_*`, `FMT_*`: display clock/power/reset/memory gating control, scratch registers, PSP/generic interrupt message registers, formatter memory power controls, GPU timer start/read controls, and external-vsync routing.
- `UNIPHY*_*`, `AUXP_IMPCAL`, `AUXN_IMPCAL`: link control, channel crossbar routing, impedance calibration, and low-level PHY tuning for display output blocks.
- `LVTMA_*`, `BL_PWM_*`, `DCIO_GSL_*`: LVTM power sequencing, backlight PWM timing/locking, and genlock/swaplock synchronization control.

Dependencies and integration role:
- These macros are consumed by low-level DRM/AMDGPU display code that reads/writes the corresponding registers, usually alongside register-address headers and bitfield helper macros/functions.
- The regular `FIELD__SHIFT` / `FIELD__MASK` pairing suggests callers assemble values with shifts/masks rather than storing raw literals in driver code.
- Repeated instance-specific namespaces (`DIGA`..`DIGG`, `UNIPHYA`..`UNIPHYG`, `D1`..`D6`) are meant to let common driver logic target multiple hardware blocks with predictable field names.

Risks:
- Any wrong mask/shift usage directly corrupts hardware programming; there is no type safety or validation in this header.
- Large repeated families make copy/paste or instance-selection mistakes easy, especially between similarly named ports/links.
- Several fields are multi-bit state/selector values, so callers must mask and position carefully rather than treating them as booleans.
- This is only a partial chunk; the final line is truncated (`DCIO_IMPCAL_CNTL_`), so research based on this excerpt should not assume the file ends here or that all related definitions are visible.

Study notes:
- Read this file as a register dictionary, not as behavior. Behavior lives wherever these macros are applied.
- The highest-value clusters in this chunk are I2C/DDC control, interrupt status fan-out, PHY/link routing, and power/reset gating, because those areas usually anchor bring-up, hotplug, EDID, and link-training code paths.
- For tracing a feature, search driver code for the register prefix first (`DC_I2C_`, `DISP_INTERRUPT_STATUS`, `UNIPHY`, `DCO_MEM_PWR`, etc.), then map written/read bits back to these macros.
