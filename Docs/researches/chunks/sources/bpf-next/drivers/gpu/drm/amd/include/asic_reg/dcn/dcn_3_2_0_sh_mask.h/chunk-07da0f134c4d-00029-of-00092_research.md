## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register bitfield header. It defines `#define` constants for register field shifts and masks, almost entirely for `C20_PHY_CR0_*` PHY control/status registers. The visible region is lane-heavy: it starts in `LANE3` TX analog/DCC/equalization state, covers extensive `LANE3` RX ASIC override/status, power, VCO calibration, CDR, adaptation, statistic, IQC, analog RX control fields, then transitions into `RAWLANE0` TX PCS override/input fields before truncating.

Important symbol patterns:

- Every register field generally has a `__FIELD__SHIFT` and `__FIELD_MASK`.
- Masks are 16-bit-style constants with `L` suffix, e.g. `0x0001L`, `0xFF00L`, `0xFFFFL`.
- Register groups are marked with comments like `//C20_PHY_CR0_LANE3_DIG_RX_ADPTCTL_ADPT_CFG_0`.
- Override registers commonly pair a value field with an `*_OVRD_EN` bit.
- Self-clearing controls are visible in fields such as `SELF_CLEAR_DISABLE`, `DAC_CTRL_SELF_CLEAR_DISABLE`, and `UPDATE_SELF_CLEAR_DISABLE`.

Major visible register areas:

- TX analog lane 3: DCC calibration controls, TX equalization override/output fields, TX analog status, TX analog control registers `TX_ANA_CREG00` through `CREG05`, and reserved override registers.
- RX ASIC lane 3: override inputs/outputs, ASIC input/output mirrors, signal detect thresholds, VCO config, EQ and DFE tap override fields.
- RX power control: per-power-state enable masks for `P0`, `P0S`, `P1`, `P2`, power-up timing, RX control/status.
- RX VCO/CDR: VCO calibration control/time/status, CDR control, DPLL frequency/bounds, lock/BER test controls.
- RX adaptation/statistics: adaptation config/status for ATT/VGA/CTLE/DFE taps, slicer/VDAC offsets, DCC offsets, SSM config/final code, sample/stat counters, pattern matching controls.
- RX analog interface: analog RX override/status fields, signal detect calibration, VCO override, calibration DAC/range, AFE override, slicer/IQ/IQC controls, loopback, termination, and analog `CREG00` through `CREG11`.
- RAWLANE0 TX PCS: lane loopback/link-number overrides and TX PCS reset/request/power/data/clock/MPLL override fields.

Dependencies are implicit C preprocessor usage only. This header supplies constants to AMDGPU/DCN register access code elsewhere; consumers likely combine masks/shifts with read-modify-write helpers. No functions, structs, includes, or executable logic are visible in this chunk.

Integration role: this is hardware ABI documentation encoded as C macros. Correctness depends on exact bit positions matching silicon/register specs. Driver code can use these definitions to program PHY behavior, calibration, loopback, lane state, power sequencing, equalization, and diagnostic/stat counters without hard-coding numeric bit layouts.

Risks and gotchas:

- The chunk begins mid-definition (`_EN_MASK 0x0001L`) and ends mid-symbol (`C20_PHY_CR0_RAWLANE0_DIG_TX_PCS_XF_OVRD_IN`), so the visible view is incomplete.
- Generated headers are easy to misuse manually: a wrong mask/shift pair can silently program the wrong hardware bit.
- Many fields are reserved; writes should preserve reserved bits unless surrounding code explicitly documents otherwise.
- Several override-enable/value pairs require coordinated writes. Setting a value without its `*_OVRD_EN`, or leaving override enabled accidentally, can change PHY behavior.
- Some names may contain copy/paste or generation anomalies visible in the chunk, e.g. `RX_PWRCTL_RX_PSTATE_P2__RX_P0_ANA_BLEEDER_EN`, and `NUN_BIN_STEPS`; these should be verified against the source register database before treating them as semantic names.
- Self-clearing controls need care in polling/update sequences; disabling self-clear can affect subsequent calibration or adjustment flows.

Study notes: read this file as a bitfield map, not as implementation logic. Group by prefix hierarchy: `C20_PHY_CR0` -> lane/rawlane -> digital/analog block -> register -> field. When tracing a driver operation, search for the register base name first, then verify the field mask and shift here. For hardware-facing changes, prefer existing helper macros and preserve reserved bits.
