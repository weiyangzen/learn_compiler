# Chunk Research: chunk_1e451807ae6a_0042

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 100866-103253

## Scope

This chunk is a generated-style AMD DCN 4.1.0 ASIC register shift/mask header slice. It contains only C preprocessor `#define` constants for 16-bit register fields. There are no functions, structs, executable statements, or inline control paths in this range.

The range starts inside `DPCSSYS_CR1_SUPX_DIG_MPLLA_ASIC_IN_2` and ends inside `DPCSSYS_CR1_LANEX_DIG_RX_STAT_STAT_CTL0`, so both boundary registers are only partially visible here.

## APIs And Constants

The public API surface is the macro namespace exposed to driver code:

- `DPCSSYS_CR1_SUPX_*__<FIELD>__SHIFT` constants define bit offsets.
- `DPCSSYS_CR1_SUPX_*__<FIELD>_MASK` constants define field masks.
- `DPCSSYS_CR1_LANEX_*__<FIELD>__SHIFT` constants define per-lane bit offsets.
- `DPCSSYS_CR1_LANEX_*__<FIELD>_MASK` constants define per-lane field masks.

The constants in this chunk cover these broad register families:

- SUPX digital MPLL A/B input fields for enable, dividers, frequency/multiplier, SSC, PMIX, clock sync, HDMI/div clocks, PHY reset, reference clock, RTUNE handshakes, and charge pump settings.
- SUPX analog controls for prescaler, RTUNE, bandgap, VREF generation, pre-regulator, MPLLA/MPLLB override, ATB measurement, PLL/VREG/charge-pump/control registers, PMIX, power-control FSM status, DAC range, lock/stable timers, PCLK timers, calibration, SSC spread type, and analog override outputs.
- Lane-level ASIC override and state fields for TX/RX requests, power state, rate, width, data enable, loopback, clock ready, detect-RX, polarity inversion, low-power detect, reset, boost controls, transceiver mode, DC coupling, FIFO/MPHY mode, terminations, IQ phase, EQ, VCO/CDR load values, and per-lane handshake outputs.
- TX power-control fields for P0/P0S/P1/P2 state programming, TX power-up timing, DCC DAC bank/address/data/control/ack fields, TX clock alignment, and TX LBERT controls.
- RX power-control fields for P0/P0S/P1/P2 state programming, RX power-up timing, VCO calibration controls/status/timers, RX LBERT, CDR controls/status, DPLL frequency/bounds, adaptive equalization configuration/status, slicer/DFE offsets, adaptation reset, DAC control selection, CR bank access, and RX statistics/match controls.

## Control Flow

There is no runtime control flow in this chunk. Control behavior is implicit in how other driver code may compose register values:

- Callers shift raw field values by the corresponding `__SHIFT` and constrain them with `*_MASK`.
- Enable/override pairs encode hardware multiplexing decisions, for example `*_OVRD_EN`, `*_OVRD_ENABLE`, `*_OVRD_SEL`, `*_CLK_EN_OVRD_EN`, and lane TX/RX override-enable fields.
- Status fields such as `*_STAT`, `*_ACK`, `*_LOCK`, `*_VALID`, `*_DONE`, `*_ERR`, and `*_RESULT` are intended to be read and decoded by external polling or state-machine code.
- Timing fields define hardware sequencing intervals but do not implement the sequence in this header.

## State

The chunk maps hardware state into named bit fields. Important state categories include:

- MPLL state: A/B enable, standby, VCO frequency, fractional-N, SSC peak/stepsize, CP/GS values, PLL lock status, calibration, reset, analog enable, feedback clock, output clocks, DAC output, PMIX mode, and power-control FSM state.
- SUPX shared analog state: bandgap enable and override, reference-clock/VPHUD controls, pre-VREG trim/mode, RTUNE configuration/status/set values, and analog comparator/clock-detect status.
- Lane TX state: request/ack, power state, rate, width, data enable, main/pre/post cursor values, HDMI mode, polarity, low-power detect, reset, boost, DCC DAC programming, clock alignment, LBERT pattern/error injection, and P-state-specific analog/digital enables.
- Lane RX state: request/ack/valid, power state, rate, width, CDR/VCO load values, CDR tracking/SSC/align controls, termination, adaptation enables, IQ phase, EQ/CTLE/DFE/VGA adaptation parameters, DPLL frequency/bounds, VCO calibration status, LBERT error count, slicer levels, and match/stat capture controls.
- Reserved and `NC` fields are explicitly mapped in many registers and should be preserved unless the hardware specification says otherwise.

## Dependencies

This header slice depends only on the C preprocessor. It has no includes or type dependencies within the requested lines.

Practical dependencies are external:

- Register address definitions are expected elsewhere, likely the paired `dcn_4_1_0_offset.h` or adjacent ASIC register headers.
- Driver register helper macros/functions elsewhere must combine these masks and shifts with MMIO read/write operations.
- Hardware semantics come from the DCN 4.1.0 register specification; this file only provides bit positions and masks.
- Consumers must use the correct instance/lane mapping for `CR1_SUPX` and `CR1_LANEX`; this chunk does not define how `X` is expanded or selected.

## Risks

- The range is generated and repetitive; hand edits risk breaking ABI-like macro names consumed across the DRM AMD display stack.
- Several fields are paired as value plus override enable. Setting a value without its corresponding override-enable bit may have no hardware effect; setting override-enable unintentionally can bypass normal hardware/firmware sequencing.
- Reserved and `NC` masks occupy real bits. Read-modify-write code must avoid clobbering reserved bits unless the caller intentionally writes a full register value from a known-safe table.
- Multi-register fields are split across registers, for example MPLL SSC peak/stepsize pieces, RX reference load values, TX VCM/VBOOST timing pieces, DPLL frequency bounds, and RX statistic masks. Consumers must combine adjacent chunks/registers consistently.
- A/B symmetry is common but not universal. MPLLA and MPLLB groups often mirror each other, while P-state and TX/RX groups have small field differences such as P2 `ALLOW_VBOOST`; copy-paste assumptions can misprogram hardware.
- This chunk exposes low-level analog, PLL, CDR, DFE, and calibration controls. Incorrect values can affect display link bring-up, signal integrity, power transitions, or lock polling.

## Unresolved Cross-Chunk References

- `DPCSSYS_CR1_SUPX_DIG_MPLLA_ASIC_IN_2` begins before line 100866. The chunk includes only its later shifts and masks, not the comment header or first shift fields for SSC/PMIX-related bits.
- `DPCSSYS_CR1_LANEX_DIG_RX_STAT_STAT_CTL0` continues after line 103253. This chunk includes only shift definitions through `STAT_RXCLK_SEL`; masks and any remaining fields are outside the requested range.
- Address macros for all registers in this slice are outside this file region and must be correlated with offset/header chunks.
- Any driver code that reads/writes these macros is outside this chunk; usage patterns, reset defaults, polling loops, and sequencing constraints cannot be verified from this range alone.
