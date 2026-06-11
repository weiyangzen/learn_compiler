## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.6 register bitfield header. It defines C preprocessor constants for register field shifts and masks, not executable logic. The visible portion covers display timing generator `OTG3`, CRC readback blocks, OPTC misc/perfmon blocks, HPD instances `HPD0` through `HPD4`, DisplayPort link block `DP0`, and the start of `DIG0`.

Important symbols follow the pattern:

- `REGISTER__FIELD__SHIFT`: bit offset for a field.
- `REGISTER__FIELD_MASK`: bit mask for that field.
- Repeated indexed hardware instances: `OTG3_*`, `HPD0_*` through `HPD4_*`, `DP0_*`, `DIG0_*`.
- Address block comments group related register namespaces, e.g. `dce_dc_optc_otg_crc320_dispdec`, `dce_dc_dio_hpd0_dispdec`, `dce_dc_dio_dp0_dispdec`.

The `OTG3_*` section describes timing-generator fields for horizontal/vertical totals, blanking, sync polarity, trigger control, stereo/interlace, CRC windows/data, update locking, global sync lock, DRR timing, DSC start position, clock control, and pipe update status. These masks are likely consumed by AMD display core register access helpers that pack/unpack hardware register fields.

The CRC320-CRC323 blocks expose 32-bit CRC result registers for multiple CRC units and channels. Most fields are full-width `0xFFFFFFFFL`, meaning the whole register value is significant. The earlier `OTG3_OTG_CRC*_DATA_*` registers split color/control CRCs into 16-bit halves.

The HPD blocks define hot-plug-detect status, interrupt control, debounce/toggle filtering, and fast-training delay fields for ports `0..4`. The repeated structure suggests instance-specific register aliases with identical layout.

The `DP0_*` block is broad: DisplayPort link status, pixel format, MSA timing/colorimetry, stream enable/disable, FIFO and TU status, DPHY training/scrambler/CRC/FEC controls, secondary data packets, audio M/N, MST/MSE slot allocation, MSO, DSC mode, metadata packets, ALPM, GSP packet controls, and symbol counters. This is ABI-adjacent hardware interface data: changing any mask or shift can break register programming.

Dependencies are implicit: this header depends on consumers using these exact macro names with AMD DRM/DC register accessor macros. It does not include types or functions in the visible chunk. Literal constants use `L` suffix, so users should be aware of signedness/width behavior when combining with 32-bit register values.

Risks and study notes:

- Treat this as hardware contract data. Manual edits are high risk unless verified against AMD register specs or generated source.
- Some names encode hardware spelling, including apparent typos such as `OTG3_OTG_DRR_CONTOL2`; consumers may rely on the exact macro name.
- Many masks occupy high bits, including `0x80000000L`; code should use unsigned-safe handling where needed.
- The chunk begins and ends mid-file, so include guards, includes, earlier register groups, and the remainder of `DIG0_DIG_FE_EN_CNTL` are not visible here.
- For compiler-study purposes, this is a useful example of macro-heavy hardware headers: preprocessing expands symbolic bitfield names into integer constants, with no type checking or namespace isolation.
