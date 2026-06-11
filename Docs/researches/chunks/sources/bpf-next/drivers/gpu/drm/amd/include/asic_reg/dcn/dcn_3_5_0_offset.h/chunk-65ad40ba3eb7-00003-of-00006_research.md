## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`

This chunk is a generated-style AMD DCN 3.5 register offset header. It defines preprocessor macros mapping display hardware register names to MMIO register offsets, plus matching `*_BASE_IDX` macros. The visible region covers later DPP2 registers, DPP3 registers, OPP/FMT/DPG/CRC blocks, OPTC/OTG timing blocks, DIO/I2C/HPD/AUX blocks, and several DC perfmon blocks.

Important symbol patterns:

- `regCNVC_CFG2_*`, `regCNVC_CUR2_*`, `regDSCL2_*`, `regCM2_*`: DPP2 conversion, cursor, scaler, and color-management registers.
- `regDPP_TOP3_*`, `regCNVC_CFG3_*`, `regCNVC_CUR3_*`, `regDSCL3_*`, `regCM3_*`: corresponding DPP3 pipeline registers.
- `regFMT0_*` through `regFMT3_*`: output formatter clamp, dither, bit depth, stereo, 420/422 handling registers.
- `regDPG0_*` through `regDPG3_*`: display pattern generator controls, dimensions, colors, status.
- `regOPPBUF*`, `regOPP_PIPE*`, `regOPP_PIPE_CRC*`: OPP buffer, pipe control, and pipe CRC registers.
- `regODM0_*` through `regODM3_*`: OPTC input / ODM data-source, format, width, clock, memory configuration.
- `regOTG0_*` through `regOTG3_*`: timing-generator registers for totals, blanking, sync, counters, interrupts, CRC windows/data, global sync, DRR, DSC start, update status.
- `regDC_I2C_*`: DC I2C controller, DDC status/speed/setup, transactions, EDID detect, data.
- `regDIO_*`, `regHPD*_*`, `regDP_AUX*_*`: display I/O status/control, hotplug detect, and DisplayPort AUX channel registers.
- `regDC_PERFMON13_*`, `14`, `16`, `17`, `18`: perf counter/perfmon register groups.

Every visible `*_BASE_IDX` is `2`, which likely selects the same register base table/index for these display blocks in the generated AMD register-access layer. The address-block comments provide hardware block names and base addresses, but the usable C interface here is the macro set itself.

Dependencies are purely preprocessor-level: consumers include this header and use the `reg...` names in register tables or register-access macros elsewhere. This file does not include types, functions, structs, or inline logic in the visible chunk.

Integration role: this is ABI/binary-tooling-relevant hardware definition data. Driver code depends on these constants matching the ASIC register map exactly; mistakes here cause reads/writes to target the wrong display hardware registers. The repeated per-instance layout is important: many blocks are replicated with predictable suffixes (`0`-`4`, DPP2/DPP3, OTG0-OTG3), enabling table-driven display pipeline programming.

Risks and caveats:

- The chunk starts mid-definition with a bare `0x0fab`, so the preceding macro name is outside the provided view.
- There is no validation logic here; correctness depends on the generated register database/source.
- Offsets are dense but not always contiguous; consumers must use the named macros, not arithmetic assumptions.
- Some visible names preserve apparent hardware spelling, e.g. `DRR_CONTOL2`, so “fixing” names manually would likely break compatibility with generated tables or existing code.
- Since only offsets are present, field masks/shifts and semantics must come from companion headers or hardware docs not shown here.

Study notes: treat this header as data, not behavior. When tracing driver logic, search for these `reg...` symbols in register-list initializers and MMIO helper macros. The useful mental model is pipeline replication: DPP handles input processing/scaling/color conversion, OPP/FMT handles output formatting, OPTC/OTG handles timing, and DIO/I2C/HPD/AUX handles connector-side control and link services.
