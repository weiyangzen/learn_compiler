# Chunk Research: chunk_59745c34594e_0046

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 110215-112945

## Scope

This chunk is a generated AMDGPU DPCS ASIC register shift header segment. It contains C preprocessor `#define` constants for bit shifts only; there are no functions, structs, executable statements, or local data objects. The definitions describe fields in 16-bit PHY control/status registers under the `C20_PHY_CR0` namespace, primarily `RAWLANEAON` lane always-on digital TX/RX blocks.

The chunk starts inside the `C20_PHY_CR0_RAWLANE3_DIG_FSM_SKIP_RX_BYPASS_STARTUP_CAL` register definition, continues through the end of the RAWLANE3 RX FSM skip/status group, contains complete `RAWLANEAON0`, `RAWLANEAON1`, and `RAWLANEAON2` TX/RX shift maps, and ends inside the `RAWLANEAON3` TX shift map at `C20_PHY_CR0_RAWLANEAON3_DIG_TX_CAL_DONE__VAL__SHIFT`.

## APIs and Exposed Definitions

The exposed API is macro-level: consumers include this header and use `...__SHIFT` constants to construct, extract, or update hardware register bitfields. The companion `...__MASK` constants and register address constants are expected to be defined elsewhere in the same generated ASIC register header family.

Visible definition groups include:

- `C20_PHY_CR0_RAWLANE3_DIG_FSM_*__SHIFT` fields for RX FSM skip controls and RX calibration status.
- `C20_PHY_CR0_RAWLANEAON{0,1,2}_DIG_TX_*__SHIFT` fields for lane-local TX firmware states, SRAM recovery, CCA counters, startup/continuous algorithm skip controls, fast flags, override inputs, MPLLA/MPLLB DCC calibration banks, TX DCC codes, calibration bank select, and TX disable input.
- `C20_PHY_CR0_RAWLANEAON{0,1,2}_DIG_RX_*__SHIFT` fields for RX startup and adaptation algorithm controls, fast flags, analog/DSP calibration offsets, DCC/IQ calibration banks, calibration status, adaptation results, TX-equivalent adaptation thresholds, adaptation controller knobs, margin/CDR controls, overrides, PMA outputs, RX inputs, and RX status outputs.
- `C20_PHY_CR0_RAWLANEAON3_DIG_TX_*__SHIFT` fields for the beginning of the fourth always-on lane TX block, from TX firmware state through `DIG_TX_CAL_DONE`; the later TX DCC code and RX definitions for lane 3 are outside this chunk.

Most single-bit control/status fields have shift `0x0` with a corresponding `RESERVED_15_*` shift. Multi-field registers commonly place paired values at `0x0` and `0x8`, or low/high selectors at `0x0` and `0x4`. Several full/half-rate DCC control registers follow the same banked pattern for banks 0-3.

## Control Flow

There is no runtime control flow in this chunk. The effective control semantics are encoded by register naming:

- `SKIP_*` fields control whether PHY firmware or hardware sequencing omits TX/RX startup, rate, continuous, or adaptation calibration steps.
- `FAST_*` fields select shortened power-up, calibration, or adaptation paths.
- `*_OVRD_IN_*` and `*_OVRD_EN` fields indicate override-capable inputs where software can force lane state or protection behavior if the corresponding override enable bit is set.
- `*_CAL_DONE*`, `*_ADAPT_DONE*`, `*_OUT_*`, and `*_STATUS` fields represent observable completion/status bits consumed by polling or diagnostic paths elsewhere.

Any actual ordering, polling, timeout, or error handling lives in driver code that writes/reads these registers; this header only supplies bit positions.

## State and Register Model

The state represented here is hardware state for C20 PHY lane 3 FSM plus always-on digital lane blocks 0-3:

- RAWLANE3 FSM state: RX calibration skip controls for VGA slicer, buffer, adaptation reload, DFE coarse/fine startup adaptation, DCC range rate/startup calibration, VGA/CTLE/ATT startup calibration, RX margining, and reset calibration completion.
- Per-lane TX state for lanes 0-2: firmware state bits, SRAM recovery control/address/iteration fields, CCA counters, startup/continuous DCC skip controls, fast flags, high-performance protection and transceiver-mode inputs, init-power-up done, disable override, MPLLA/MPLLB DCC banks and calibration completion, aggregate TX DCC codes, recalibration bank select, and TX disable.
- Per-lane RX state for lanes 0-2: startup/continuous calibration skips, adaptation skip controls, fast flags, VDAC/IDAC offsets, sigdet and trim calibration, DCC and IQ calibration banks, banked adaptation outputs for ATT/VGA/CTLE/DFE/IQ/reference error, adaptation done status, TX-EQ feedback thresholds, controller parameters, margin/CDR controls, override inputs/outputs, PMA override outputs, RX input enables, and signal detect outputs.
- Partial lane 3 TX state: the chunk defines lane 3 TX controls/status through aggregate `TX_CAL_DONE` only.

The macros do not store values themselves. They define bit offsets used against hardware register values, likely `uint16_t` or wider register access values, with reserved fields documenting unused high bits.

## Dependencies

This chunk depends on generated naming consistency across AMDGPU ASIC register headers:

- Address/register-name definitions for the same `C20_PHY_CR0_*` registers must exist in a companion offset/header file.
- Field masks for the same register fields must exist earlier or elsewhere in `dpcs_4_2_3_sh_mask.h`.
- Driver code must combine these `__SHIFT` constants with matching masks and register access helpers from the AMDGPU DRM stack.
- Hardware semantics come from the DPCS 4.2.3/C20 PHY register specification; they are not documented in this header beyond symbolic names.

The chunk is also structurally dependent on adjacent generated sections because it begins and ends in the middle of logical register families.

## Risks

- Manual edits are high risk: the file is generated-like and consists of thousands of repetitive macros. A one-character mismatch in lane number, bank number, field name, or shift value could silently corrupt register programming.
- Because lanes 0-2 repeat nearly identical TX/RX layouts, copy/paste or generator bugs could be hard to catch by inspection.
- Reserved-field shifts are exposed alongside active fields. Callers must not treat reserved definitions as writable feature bits.
- The chunk boundary splits complete logical groups. A per-file summary must merge adjacent chunks before making claims about the full RAWLANE3 FSM or RAWLANEAON3 lane layout.
- Shift values imply 16-bit fields, but callers using wider register values must still apply the matching mask; shifting alone is insufficient to preserve neighboring fields.

## Unresolved Cross-Chunk References

- Previous chunk: contains the start of `C20_PHY_CR0_RAWLANE3_DIG_FSM_SKIP_RX_BYPASS_STARTUP_CAL`; this chunk starts with only its reserved-field shift, so the active `SKIP_RX_BYPASS_STARTUP_CAL` field is outside this chunk.
- Previous chunk: likely contains earlier RAWLANE3 FSM skip controls such as DCC continuous/rate, sigdet, VGEN, IQC, DCC data/bypass/phase, and full/half/error startup calibration fields.
- Next chunk: contains the remaining fields for `C20_PHY_CR0_RAWLANEAON3_DIG_TX_CAL_DONE`, then lane 3 TX DCC code/bank/input definitions and the full lane 3 RX definition block.
- External code references are not visible in this chunk; usage must be checked in AMDGPU source files that include `dpcs_4_2_3_sh_mask.h` and write/read matching DPCS registers.
