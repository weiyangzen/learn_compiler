## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for `C20_PHY_CR0_LANE0` RX analog fields and `C20_PHY_CR0_LANE1` TX/RX PHY control/status blocks. There is no executable logic here; the file supplies symbolic bit positions used by driver code to compose, read, and update hardware register values.

Important symbols follow a consistent pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the masked bit range, usually 16-bit wide values with `L` suffix.
- Register comment markers such as `//C20_PHY_CR0_LANE1_DIG_TX_PWRCTL_TX_PSTATE_P0` group fields belonging to one hardware register.

The visible register groups cover several PHY areas:

- Lane 0 RX analog calibration/status/override fields, including signal detect calibration, VCO override, RX calibration muxes, DAC controls, AFE trim, loopback, slicer controls, IQ bypass/data overrides, termination code controls, and RX analog status.
- Lane 1 ASIC TX override and ASIC input/output fields, including reset, invert, data enable, request, low-power detect, pstate, rate, width, MPLL select, RX detect, flyover, beacon, boost, TX cursor/equalization, DCC, FIFO, LBERT, statistics, and clock alignment.
- Lane 1 TX power-control fields for `P0`, `P0S`, `P1`, and `P2`, plus power-up timing and TX status/control registers.
- Lane 1 analog TX override/status/config fields, including clock/refgen enables, VCM hold, voltage regulator controls, loopback, RX detect, termination code, DCC calibration, equalization override/status, and analog configuration registers.
- Lane 1 ASIC RX override/input/output fields, including reset/invert/data/req/pstate/rate/width, CDR/VCO, DCC, signal detect, CTLE/VGA/DFE equalization taps, IQ, AFE bias, and adaptation status.
- Lane 1 RX power-control, VCO calibration, CDR/DPLL, LBERT, and adaptation control configuration fields.

Dependencies are implicit C preprocessor use only. This header depends on consumers knowing the matching register addresses and using these masks with AMD DRM register access helpers elsewhere. No includes, types, functions, structs, or macros from other headers are visible in this chunk.

Its integration role is ABI/binary-tooling relevant because these constants encode the hardware register layout. Driver code using these names can avoid open-coded bit shifts when programming the DCN PHY. The naming also suggests the file is paired with address headers and possibly generated from hardware register specs.

Risks and caveats:

- Any wrong mask or shift directly causes incorrect MMIO programming.
- Reserved fields are named and masked; consumers should avoid writing nonzero values unless surrounding code deliberately preserves register contents.
- Many override fields have paired value and enable bits, so setting only a value field may have no hardware effect.
- Several fields are self-clearing or disable self-clear behavior, so polling/write sequencing matters in consuming code.
- This chunk starts and ends mid-file; the first visible line appears truncated and the final macro group is cut off at `C20_PHY_CR0_LANE1_DI`, so this is only a partial view.

Study notes: treat this as a register map, not handwritten logic. When reading driver code against it, first identify the register prefix, then pair each `_MASK` with its `_SHIFT`. Pay special attention to `OVRD_EN`, `SELF_CLEAR_DISABLE`, `STATUS`, `STAT`, `PSTATE`, `VCO_CAL`, `CDR`, `DPLL`, and `ADPT` names because they distinguish control writes, latched hardware state, calibration flow, and adaptive equalization state.
