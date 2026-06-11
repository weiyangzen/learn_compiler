## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU DCN 3.2.0 ASIC register bitfield header. It defines `#define` constants for register field shifts and masks, mostly 16-bit `..._MASK` values with matching `...__SHIFT` values. No functions, types, includes, or include guards are visible in this partial view.

Important symbol families visible:

- `C20_PHY_CR2_LANE0_DIG_RX_*`: lane 0 receive-side PHY fields.
- `RX_VCOCAL_*`: VCO calibration controls/status, including reset, continuous calibration, calibration done, frequency tune, timing, and FSM status fields.
- `RX_CDR_*`: clock/data recovery controls, SSC counts, gain override, DPLL frequency/bounds, and CDR status.
- `RX_ADPTCTL_*`: receive adaptation controls/status for CTLE, VGA, ATT, DFE taps, slicer offsets, DCC offsets, SSM search, fast flags, and reset controls.
- `RX_STAT_*`: statistic/sample counters, match controls, counter freeze/enable bits, load/stop controls, and comparator clock controls.
- `ANA_XF_RX_*`: analog/digital bridge fields for RX power, override, VCO, calibration, AFE, slicer, IQC, loopback, termination, and analog status.
- `C20_PHY_CR2_LANE1_DIG_*`: transition into lane 1 definitions, mainly TX-side ASIC override/input/output, TX power states/timing, TX DCC, TX stat counters, clock align, LBERT test pattern, FIFO, analog TX override/status/calibration, and analog CREG fields.

The file’s integration role is ABI-like hardware register description for AMD display/PHY code. Driver code can combine these masks and shifts with register read-modify-write helpers to set or extract individual fields without hardcoding bit positions. The naming convention encodes block, lane, register, and field, so downstream code depends on exact macro spelling.

Dependencies are implicit: this header depends only on the C preprocessor in the visible chunk, but consumers likely depend on AMD register helper macros elsewhere. The `L` suffix on mask constants makes them long integer constants, which matters for C expression typing.

Risks and caveats:

- This chunk begins mid-token/mid-file: the first visible line lacks `#define`, so analysis should treat it as a boundary artifact, not necessarily invalid source.
- Reserved fields are explicitly defined; writers must avoid accidentally modifying reserved bits unless hardware documentation requires it.
- Most fields are 16-bit masks. Using wider register helpers incorrectly, or failing to shift values before masking, can silently program wrong bits.
- Lane 0 and lane 1 symbols are similar but not interchangeable; copy/paste mistakes across lanes or RX/TX blocks would be hard to spot.
- Generated register headers should generally not be manually edited unless regenerating from the authoritative register database.

Study notes: read each macro name from right to left: field name, register name, block/lane path. For any field write, use the `__SHIFT` to position the value and the `MASK` to clear/limit it. For status fields such as `*_DONE`, `*_FSM_STATE`, `*_STAT_OUT_*`, and `*_STAT_IN_*`, expect read-only or hardware-updated semantics even though this header itself does not encode access direction.
