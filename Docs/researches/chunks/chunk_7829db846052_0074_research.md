# Chunk Research: chunk_7829db846052_0074

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 178197-180690

## Scope

This chunk is a generated DCN 3.2.0 shift/mask header slice for C20 PHY CR3 raw-lane always-on (`RAWLANEAON`) digital TX/RX registers. It contains only C preprocessor constants and register-name comments; there are no C functions, structs, enums, storage definitions, or executable statements.

The visible API surface is 2075 `#define` constants under 419 register-comment blocks. Each field is exposed as a `__SHIFT` macro plus a matching `_MASK` macro for consumers that pack or decode MMIO register bitfields.

The chunk starts mid-register at the last four macros for `C20_PHY_CR3_RAWLANEAON0_DIG_RX_DCC_HALF_PHASE_BANK_2` and ends mid-register at the first shift macro for `C20_PHY_CR3_RAWLANEAON2_DIG_RX_CONT_ALGO_CTL`, so both edge register definitions require adjacent chunks for a complete inventory.

## APIs And Data Defined

- `C20_PHY_CR3_RAWLANEAON0_DIG_RX_*`: completes part of RX DCC/IQ calibration bank 2, defines bank 3 DCC/IQ/cal-done fields, then covers bank selection, current DCC/IQ code readback, IQ/adaptation control, adaptation result banks 0-1, DFE tap1 offset banks, adaptation done flags, RX-to-TX equalization direction/threshold controls, `ADPT_CTL_0..28`, IQ margin, CDR detector/recovery timing, override inputs, signal-detect controls, override outputs, PMA override outputs, live RX inputs, and RX outputs.
- `C20_PHY_CR3_RAWLANEAON1_DIG_TX_*`: defines firmware state/status registers, SRAM recovery controls and counters, CCA loop/wait counters, TX startup/continuous algorithm skip controls, fast flags, high-power protection and transceiver-mode override/input fields, init power-up done, TX override input, MPLLA/MPLLB DCC range/full/half calibration banks 0-3, per-bank and aggregate MPLL/TX cal-done flags, live DCC code registers, TX cal-bank select, and TX disable input.
- `C20_PHY_CR3_RAWLANEAON1_DIG_RX_*`: defines RX startup calibration skip masks, startup adaptation skip masks, continuous algorithm skip masks, fast flags, analog calibration/offset fields, signal-detect and AFE trim, reference/DFE/setup VDAC/IDAC offsets, VDAC range selection, IQ calibration limits/reset/adjust, full DCC/IQ bank 0-3 definitions, live DCC/IQ code registers, adaptation result banks 0-1, DFE tap1 offsets and valid flags, adaptation done flags, RX-to-TX equalization threshold controls, `ADPT_CTL_0..28`, CDR/signal-detect/override/input/output fields, and PMA override outputs.
- `C20_PHY_CR3_RAWLANEAON2_DIG_TX_*`: repeats the same TX firmware, SRAM recovery, CCA, algorithm control, fast flag, override, MPLLA/MPLLB DCC, cal-done, DCC code, bank-select, and TX-disable surfaces visible for `RAWLANEAON1`.
- `C20_PHY_CR3_RAWLANEAON2_DIG_RX_*`: begins the RX startup calibration/adaptation control surface for lane AON2. The range includes `STARTUP_CAL_ALGO_CTL_0`, `STARTUP_CAL_ALGO_CTL_1`, `STARTUP_ADAPT_ALGO_CTL_0`, and only the first `CONT_ALGO_CTL__SKIP_RX_AFE_CAL_CONT__SHIFT` line before the chunk ends.

All macros are scalar integer constants. Masks use `L`-suffixed literals, usually 16-bit masks such as `0x00FFL`, `0xFFFCL`, or one-bit masks, matching the narrow C20 PHY register fields represented in this part of the generated header.

## Control Flow

There is no software control flow in this chunk. The declaration order mirrors hardware register grouping:

1. Tail of `RAWLANEAON0` RX calibration/adaptation/override definitions.
2. Complete `RAWLANEAON1` TX control/calibration definitions.
3. Complete `RAWLANEAON1` RX startup, calibration, adaptation, DCC, override, and status definitions.
4. Complete `RAWLANEAON2` TX control/calibration definitions.
5. Start of `RAWLANEAON2` RX startup and continuous-algorithm control definitions.

Runtime code outside this header will use these constants in read/modify/write flows: clear a field with `_MASK`, shift a field value with `__SHIFT`, combine it into a register value, and write through AMDGPU/DCN register access helpers paired with the matching register-address header.

Several macro groups describe hardware state-machine controls even though the file has no branches: startup calibration skip bits, startup adaptation skip bits, continuous calibration/adaptation skip bits, fast-path flags, DCC calibration bank selection, calibration done status, SRAM recovery iteration controls, TX CCA counters, TX power/transceiver override inputs, signal detect filters, and CDR recovery controls.

## State And Hardware Semantics

- The header itself has no mutable software state or side effects. It describes hardware-visible register fields that other code can read or write.
- DCC and IQ calibration state appears in banked form. RX bank fields distinguish full-rate and half-rate values, common-mode and differential values, data/bypass/phase paths, and per-bank cal-done status. TX bank fields distinguish MPLLA/MPLLB, DCC range, full/half values, and per-bank cal-done status.
- Adaptation state is represented by ATT, VGA, CTLE, DFE tap1-5, IQ, reference-error, DFE tap1 per-slicer offsets, and adaptation-done flags for banks 0 and 1. Valid-bit fields indicate which tap1 offset lanes/slices are meaningful.
- Algorithm control registers are mostly skip/enable-style bitmaps. `STARTUP_CAL_ALGO_CTL_*`, `STARTUP_ADAPT_ALGO_CTL_0`, and `CONT_ALGO_CTL` expose which calibration/adaptation phases firmware or hardware should bypass.
- Override registers follow the common generated pattern of value bits plus enable bits. Examples include TX high-power protection, lane transceiver mode, TX override input, RX PMA outputs, signal-detect override/masking, and RX override input/output fields.
- Status/readback surfaces include firmware state, SRAM recovery address/iteration, TX/RX calibration done, live DCC code, live RX input/output fields, PMA override output, and init power-up done.
- Reserved fields are explicitly represented with masks such as `RESERVED_15_2_MASK`, `RESERVED_15_8_MASK`, or `RESERVED_15_14_MASK`. Consumers should preserve reserved bits unless the surrounding register-access convention says otherwise.

## Dependencies

- This slice depends on the rest of `dcn_3_2_0_sh_mask.h` for complete macro families at the chunk edges and for consistent naming across other C20 PHY lanes.
- Practical use depends on companion generated DCN 3.2.0 register-offset headers that define the addresses for the same `C20_PHY_CR3_RAWLANEAON*` register names.
- Consumers are expected to be AMDGPU display/DCN PHY code and generated register tables that include this header with register-access helper macros/functions.
- Legal values and side effects for fields such as DCC codes, IQ calibration values, CCA counters, CDR thresholds, transceiver modes, and adaptation controls are not defined here; they depend on the C20 PHY hardware specification and firmware protocol.
- The macro names are the ABI-like source interface. Renaming or normalizing repeated lane blocks would break consumers even if the numeric masks stayed identical.

## Risks And Invariants

- Edge truncation is significant: the first register lacks its comment and earlier macros in this chunk, and the final `RAWLANEAON2_DIG_RX_CONT_ALGO_CTL` block is incomplete.
- Lane repetition creates copy/paste risk. `RAWLANEAON1` and `RAWLANEAON2` TX groups are structurally similar, and `RAWLANEAON0`/`RAWLANEAON1` RX groups overlap heavily, but their prefixes are not interchangeable because they target different hardware lane instances.
- Many fields control resets, calibration starts/skips, continuous adaptation, power-up completion, TX disable, and override enables. Incorrect writes can disrupt link training or force PHY state away from firmware/hardware control.
- Several masks cover high reserved ranges. Full-register writes assembled without preserving reserved fields could disturb undocumented hardware bits.
- The `L` suffix on masks produces `long` constants. Consumers should use register-width unsigned types when composing values to avoid signedness surprises around high-bit masks such as `0x8000L`.
- Shift/mask pairs must remain numerically paired. Mechanical edits that change only one of a `__SHIFT`/`_MASK` pair would silently corrupt field packing.

## Unresolved Cross-Chunk References

- Lines before 178197 contain the start of `C20_PHY_CR3_RAWLANEAON0_DIG_RX_DCC_HALF_PHASE_BANK_2` and the earlier `RAWLANEAON0` RX bank 0-2 DCC definitions.
- Lines after 180690 contain the rest of `C20_PHY_CR3_RAWLANEAON2_DIG_RX_CONT_ALGO_CTL` and likely the continuation of `RAWLANEAON2` RX calibration, adaptation, DCC, override, and status definitions.
- Register address macros, reset/default values, access widths, write-one-clear behavior, and legal enum-like values are outside this shift/mask chunk.
- Runtime call sites that decide when to program TX/RX calibration banks, adaptation controls, override enables, signal-detect filters, and CDR timing are outside this file slice.
