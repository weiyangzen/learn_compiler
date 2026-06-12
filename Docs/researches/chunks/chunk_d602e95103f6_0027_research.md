# Chunk Research: chunk_d602e95103f6_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 64107-66460

## Scope And Role

This chunk is a generated AMDGPU NBIO 6.1 shift/mask header slice. It contains preprocessor constants only; it defines no C functions, structs, enums, storage, branches, loops, or runtime allocation.

The visible API is the bitfield macro namespace for a Synopsys/DesignWare-style E12MP x4 PCIe PHY block instance named `DWC_E12MP_PHY_X4_NS_X4_1`. Downstream AMDGPU register-access code combines these `__SHIFT` and `_MASK` constants with companion address/default headers to compose, update, and decode 16-bit PHY register words.

The line window starts inside `DWC_E12MP_PHY_X4_NS_X4_1_SUP_DIG_MPLLA_MPLL_PWR_CTL_MPLL_OVRD`, covers a large supervisor/MPLL/RTUNE section and almost all of lane 0 digital/analog PHY control/status fields, then ends at the first shift of `LANE1_DIG_ASIC_RX_OVRD_IN_1`.

## APIs And Exported Constants

The exported names follow the generated convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset used to encode or extract a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask used to isolate, clear, or preserve a field.
- `//<REGISTER>` comments group the following shift/mask definitions.

This chunk has 2,138 `#define` lines across 217 visible register groups: 1,068 shift macros and 1,070 mask macros. Most masks are 16-bit literals with an `L` suffix, matching the narrow PHY-register layout used throughout this section.

Major visible register families:

- `SUP_DIG_MPLLA_*`: tail of MPLLA power-control override, MPLLA power-control status, timing thresholds, coarse-tune/skipcal controls, and spread-spectrum clocking phase/frequency fields.
- `SUP_DIG_MPLLB_*`: complete MPLLB calibration control, override, power-control status, timing thresholds, coarse tune, skip calibration, and SSC fields mirroring the MPLLA layout.
- `SUP_ANA_MPLLA_*` and `SUP_ANA_MPLLB_*`: analog MPLL miscellaneous, override, and ATB measurement/control fields for both PLLs.
- `SUP_ANA_RTUNE_*`, `SUP_ANA_SWITCH_*`, `SUP_ANA_BG`, and `SUP_DIG_RTUNE_*`: RTUNE comparator/control fields, switch power/misc measurement muxing, bandgap controls, RTUNE counters, status, set values, and per-direction status outputs.
- `LANE0_DIG_ASIC_*`: lane 0 ASIC-facing override and mirror fields for lane loopback, TX/RX request/ack, P-state, rate, width, MPLL selection, TX pre/main/post cursor controls, RX VCO/ref load values, CDR/alignment/termination controls, and RX equalizer override/status fields.
- `LANE0_DIG_TX_PWRCTL_*` and `LANE0_DIG_TX_LBERT_CTL`: lane 0 TX P-state programming, TX power-up timing, and loopback/BERT test fields.
- `LANE0_DIG_RX_PWRCTL_*`, `LANE0_DIG_RX_VCOCAL_*`, `LANE0_DIG_RX_CDR_*`, `LANE0_DIG_RX_DPLL_*`, `LANE0_DIG_RX_ADPTCTL_*`, and `LANE0_DIG_RX_STAT_*`: lane 0 RX P-state programming, timing, VCO calibration, alignment, LBERT, CDR, DPLL frequency bounds, adaptation controller configuration/status, and RX statistics/match counters.
- `LANE0_DIG_ANA_*` and `LANE0_ANA_*`: lane 0 digital-to-analog override outputs plus direct analog TX/RX power, termination, equalization, ATB, DCC, CDR/AFE, slicer, calibration mux, and status fields.
- `LANE1_DIG_ASIC_*`: beginning of lane 1 ASIC-facing override fields through `RX_OVRD_IN_0`, plus the first shift for `RX_OVRD_IN_1`.

## Control Flow

There is no direct runtime control flow in this chunk. It is declarative register metadata.

The structural flow is sequential hardware-block metadata:

1. Finish an MPLLA override register that began before this range.
2. Define MPLLA status/timers/SSC fields, then the corresponding MPLLB control/status/timer/SSC fields.
3. Define common supervisor analog and RTUNE fields.
4. Define lane 0 ASIC override and ASIC mirror fields for TX/RX control paths.
5. Define lane 0 TX power-control and RX power/calibration/CDR/DPLL/adaptation/statistics fields.
6. Define lane 0 digital-analog and direct analog TX/RX control/status fields.
7. Start the repeated lane 1 ASIC override block.

Runtime control flow is expected in callers outside this file: driver code selects an NBIO/PHY register address, builds a value by masking and shifting fields from this header, performs MMIO/SMN register writes or read-modify-writes, then polls status bits such as PLL state, ACK, calibration-ready, CDR status, RTUNE status, VCO status, or RX statistics.

## State And Data

All state described here is hardware state encoded in register bitfields, not software-owned state.

Important state categories:

- PLL and clock state: MPLLA/MPLLB calibration load counters, skip/external calibration flags, coarse tune values, power-control FSM state, PLL lock/power/clock-enable status, VCO/pclk/fbclk timing thresholds, fractional/SSC phase/frequency controls, and ATB measurement selections.
- Supervisor analog state: MPLL analog bias/power/PLL control overrides, RTUNE comparator mode/value, switch measurement selection, bandgap enable/voltage/current test fields, and RTUNE RX/TX up/down set/status values.
- Lane handshake state: lane loopback, TX/RX request and ACK, data enable, reset, low-power detect, rate, width, P-state, MPLL selection, detect-RX request/result, and override-enable bits.
- TX lane state: TX disable/beacon/VBOOST/IBOOST, main/pre/post cursor values and override enables, P0/P0S/P1/P2 power-state contents, analog/digital enable controls, reset/data/serializer controls, RX detect permission, power-up timing, and LBERT trigger/pattern state.
- RX lane state: RX reset/invert/data enable/request, CDR tracking/SSC/alignment, LOS threshold and filters, termination mode, AFE/DFE adaptation enables, VCO/ref load values, P-state power contents, VCO calibration controls/status, CDR gain/counter/status, DPLL frequency/bounds, and adaptation controller thresholds/gains/saturation/error-initialization fields.
- RX statistics and debug state: match masks/values, status sample counters, stat count outputs, calibration comparison clock control, and multiple status-control selector fields.
- Lane analog state: TX term/equalization/boost override outputs, RX power/VCO/calibration/DAC/AFE/CTLE/scope/slicer controls, analog status bits, ATB muxes, DCC override codes, CDR AFE settings, RX termination, and regulator/slicer measurement controls.

Many fields are repeated as value/enable pairs, such as `*_OVRD_*` plus `*_EN`, or register-state mirrors paired with override inputs. Consumers usually must program the value bits and the relevant enable bit together for the intended hardware effect.

## Dependencies

This chunk depends on the generated AMDGPU ASIC-register include ecosystem:

- Companion NBIO 6.1 address headers provide the register offsets or SMN addresses. This `*_sh_mask.h` file only provides field positions and masks.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h` contains default values for the same `DWC_E12MP_PHY_X4_NS_X4_1_*` registers, including the MPLLA/MPLLB, lane 0, and lane 1 groups visible here.
- Earlier and later sections of `nbio_6_1_sh_mask.h` provide adjacent fields in the same macro namespace. This chunk begins and ends in the middle of logical register families.
- Downstream register helper macros/functions must preserve the generated spelling exactly. Field names are long and highly repetitive; compile-time checking generally verifies only that a macro exists, not that the caller paired the correct register instance with the correct field.

Repository search in this range primarily finds the generated header and the companion defaults, indicating these exact long PHY field names may be consumed indirectly through generated tables or only by low-level bring-up/debug paths rather than by many hand-written C call sites.

## Risks And Edge Cases

- These macros are hardware ABI data. A wrong shift or mask can compile cleanly while programming the wrong PHY bits, affecting PCIe link training, PLL lock, calibration, equalization, power sequencing, or debug measurements.
- The chunk starts at line 64107 inside `SUP_DIG_MPLLA_MPLL_PWR_CTL_MPLL_OVRD`. The first shifts for `OVRD_SEL`, `MPLL_FBDIGCLK_EN`, and `MPLL_PCLK_EN`, plus the register comment marker, are outside this chunk.
- The chunk ends at line 66460 after only `LANE1_DIG_ASIC_RX_OVRD_IN_1__RX_REF_LD_VAL__SHIFT`. The rest of that lane 1 register and subsequent lane 1 groups are outside this chunk.
- MPLLA and MPLLB groups are near mirrors but not safely interchangeable. Copying an `MPLLA` field into an `MPLLB` register access, or vice versa, can silently target the wrong PLL block.
- Lane 0 and lane 1 ASIC override groups are repeated. Cross-lane copy errors can compile because field layouts are similar and macro names differ only by lane number.
- Reserved fields have explicit masks. Write paths should preserve read values or use known-safe defaults rather than writing arbitrary reserved bits.
- Status, ACK, and override-enable fields have different semantics even when adjacent. Polling an ACK bit with a value mask, or setting an override-enable without first setting the intended override value, can produce stale state or force unintended link behavior.
- Several values span multiple related registers, including TX cursor settings, RX load values, CDR/DPLL/adaptation parameters, and statistics/match controls. Partial updates can leave hardware in an inconsistent tuning state.

## Unresolved Cross-Chunk References

- The beginning of `DWC_E12MP_PHY_X4_NS_X4_1_SUP_DIG_MPLLA_MPLL_PWR_CTL_MPLL_OVRD` is in the previous chunk, including the comment marker and first three field shifts.
- Earlier supervisor input/mirror registers such as MPLLA/MPLLB reference clock, divider, ASIC input, and broader power/override setup are before this line range.
- The remainder of `DWC_E12MP_PHY_X4_NS_X4_1_LANE1_DIG_ASIC_RX_OVRD_IN_1` and the rest of lane 1 digital, analog, RX/TX power, calibration, and status coverage continue after this chunk.
- Register addresses, register widths, reset/default values, and any higher-level programming sequences are not defined in this shift/mask chunk and must be resolved from companion NBIO generated headers and AMDGPU driver code.
