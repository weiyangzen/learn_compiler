## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

Partial view of a generated-style AMD DCN 4.1.0 ASIC register bitfield header. This chunk contains only C preprocessor `#define`s for register field shifts and masks; there are no functions, structs, includes, conditionals, or executable logic visible.

Purpose: provide symbolic bit positions (`__SHIFT`) and bit masks (`_MASK`) for hardware register fields used by AMD display/audio/PHY code. The visible range covers:
- `AZF0INPUTENDPOINT7_*`: Azalia/HD-audio codec input pin fields, including widget capabilities, pin capabilities, unsolicited response, input pin sense, multichannel enable, HBR, channel allocation, hot-plug, infoframe, and LPIB snapshot/status fields.
- `DPCSSYS_CR0_SUP_*`: supervisor/digital/analog PHY control fields for reference clocks, MPLLA/MPLLB configuration, SSC, charge pump, bandgap, RTUNE, power-up timing, override inputs/outputs, and status.
- `DPCSSYS_CR0_LANE0_*`: lane 0 TX/RX override, ASIC input/output, power-state, timing, DCC DAC, clock alignment, LBERT, RX statistic/match/counter, and analog TX/EQ/status fields.

Important symbol pattern:
- Each register field usually has two macros:
  - `REGISTER__FIELD__SHIFT`
  - `REGISTER__FIELD_MASK`
- Masks use hex constants with `L` suffix, mostly 16-bit fields for `DPCSSYS_CR0_*` and 32-bit fields for `AZF0INPUTENDPOINT7_*`.
- Repeated A/B PLL families are mirrored as `MPLLA_*` and `MPLLB_*`, often with identical layouts.
- Repeated power-state layouts appear for `TX_PSTATE_P0`, `P0S`, `P1`, and `P2`.

Dependencies visible: none directly. This chunk is standalone preprocessor data, but its practical consumers are register access helpers or MMIO programming code that need masks/shifts for field packing and extraction.

Integration role: this header is ABI/binary-tooling-relevant because it encodes hardware register layout. Driver code can combine these masks and shifts to read, write, or update specific GPU display/audio/PHY register fields without hard-coding numeric bit positions.

Risks:
- Manual edits are high risk; a single incorrect shift or mask can corrupt unrelated hardware fields.
- Reserved fields are explicitly defined in many registers. Consumers should avoid writing nonzero reserved bits unless hardware documentation requires it.
- Some masks cover full 32-bit values, e.g. `0xFFFFFFFFL`; code must use appropriately sized integer types.
- The chunk starts and ends mid-file, so include guards, surrounding address definitions, and later continuation of `DPCSSYS_CR0_LANE0_...` are not visible.
- Similar `MPLLA`/`MPLLB` and repeated lane/power-state definitions are easy to confuse during review.

Study notes: treat this as a generated register map, not hand-authored logic. When researching behavior, search for consumers of exact macro prefixes such as `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_HOT_PLUG_CONTROL`, `DPCSSYS_CR0_SUP_DIG_MPLLA_OVRD_IN_0`, or `DPCSSYS_CR0_LANE0_DIG_TX_PWRCTL_TX_PSTATE_P2` rather than trying to infer behavior from masks alone.
