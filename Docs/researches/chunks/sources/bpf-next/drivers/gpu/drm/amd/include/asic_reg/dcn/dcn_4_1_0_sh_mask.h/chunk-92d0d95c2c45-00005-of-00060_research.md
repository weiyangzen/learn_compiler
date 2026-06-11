## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a hardware register field header for AMD DCN 4.1.0 display blocks. It defines C preprocessor constants for bit shifts and masks, using the pattern `BLOCK_REGISTER__FIELD__SHIFT` and `BLOCK_REGISTER__FIELD_MASK`. These constants are consumed by driver code that packs, extracts, or updates memory-mapped display registers.

Important visible register groups:

- `HUBP3_*`: hub pipe controls, including clock gating/status, VM page config, MALL usage/sub-viewport config, MCACHE IDs, clock-measure windows, and MALL status bits.
- `HUBPREQ3_*`: request-side hub pipe fields for surface pitch/addressing, flip control and interrupts, in-use/earliest-in-use surface tracking, VM/TLB controls, TTU/QoS timing, prefetch/vblank/flip/nominal timing parameters, cursor timing, memory power control/status, UCLK p-state forcing, and detailed status registers.
- `HUBPRET3_*`: return-side hub pipe fields for buffer/crossbar control, memory power, read-line interrupt/status/value windows.
- `CURSOR0_3_*`: cursor plane registers for enable/mode, surface address, size, position, hot spot, stereo offset, memory power, DMDATA, and HUBP 3D LUT address/control/timing.
- `CNVC_CFG0_*` and beginning of `CNVC_CFG1_*`: converter configuration for surface pixel format, format control, FP bias/scale, color keying, alpha LUT, pre-dealpha/re-alpha, pre-CSC matrices, coefficient format, and pre-degamma.
- `CM_CUR0_*`: cursor color-management controls, colors, FP scale/bias, and cursor matrix registers.
- `DSCL0_*`: scaler and line-buffer configuration, coefficient RAM access, filter ratios/init values, output/overscan dimensions, memory power controls, EASF/ringing/blur filter tuning, image sharpening, LUT access, and PWL segment parameters.
- `CM0_*`: color-management post-CSC, gamma correction LUT/index/data/control, RAM A/B region programming, HDR multiplier, memory power, dealpha, coefficient format, and debug registers.
- `DPP_TOP0_*`: DPP top-level clock/reset, CRC, and host-read rate controls.
- `CNVC_CFG1_*`: second converter instance begins and mirrors visible `CNVC_CFG0_*` layout before the chunk ends mid-define.

Dependencies are implicit preprocessor use only: this file has no functions, structs, includes, or executable logic in the visible chunk. It depends on exact hardware register layout and on driver-side macros/helpers elsewhere that combine `*_SHIFT` and `*_MASK` values for register access.

Integration role: this is ABI/binary-tooling-relevant hardware metadata. Values must match the ASIC register specification exactly because driver register writes use these constants to control display scanout, memory requests, cursor planes, color conversion, scaling, gamma, power gating, interrupts, and debug/CRC behavior.

Risks:

- Any incorrect shift/mask silently corrupts adjacent hardware fields.
- Many repeated instance blocks (`CNVC_CFG0`/`CNVC_CFG1`, RAMA/RAMB regions, PWL segment arrays) are easy to desynchronize during manual edits.
- Register fields with clear/status semantics, such as interrupt clears, underflow clears, update-pending bits, and power-state fields, can have side effects when written.
- The chunk starts and ends inside the file, so surrounding guards, includes, earlier `HUBP3` fields, later `CNVC_CFG1` fields, and any generated-file metadata are not visible here.

Study notes: treat this as generated register-definition source, not hand-authored logic. Read names hierarchically: prefix identifies display block/instance, middle identifies register, suffix identifies field. For each field, the mask width plus shift determines the legal packed value range. For example, `*_ADDRESS` low masks are often `0xFFFFFFFFL`, high address fields commonly use `0x0000FFFFL`, and many paired fields split low/high halves at shift `0x0` and `0x10`.
