# Chunk Research: chunk_dde6fd8f20f1_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 62033-64416

## Scope

This chunk is a generated AMD DPCS 4.2.2 register shift/mask header slice. It is data-only C preprocessor content: there are no functions, structs, enums, inline helpers, statements, or runtime branches.

The range contains 2,121 visible `#define` lines and 260 visible `//DPCSSYS...` register comments. It starts inside `DPCSSYS_CR2_LANEX_DIG_RX_DPLL_FREQ_BOUND_1`, after that register's `LOWER_FREQ_BOUND` and `RESERVED_15_10` shift macros, and begins with the matching mask macros. It then covers a large part of the `DPCSSYS_CR2_*` lane/register field map and crosses at line 64329 into `// addressBlock: dpcssys_cr3_rdpcstxcrind`. The chunk ends inside `DPCSSYS_CR3_SUP_DIG_MPLLA_OVRD_IN_0`, after the `MPLLA_FREQ_VCO_MASK` macro; the remaining masks for that register continue in the next chunk.

## APIs And Data Defined

- The public API surface is a generated set of field constants named like `DPCSSYS_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros define bit positions in 16-bit DPCS/PHY control and status registers. Values are written in hex, usually from `0x0` through `0xf`.
- `_MASK` macros define the corresponding bit masks, commonly with 16-bit values formatted as 32-bit hex with an `L` suffix, for example `0x000003FFL`, `0x00008000L`, or `0x0000FFFEL`.
- The first complete register group in this chunk is `DPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_0`, whose fields configure adaptation timing and start control: `N_TOP_ASM1`, `N_TGG_ASM1`, `START_ASM1`, and `ADPT_CLK_DIV4_EN`.
- The last partially visible group is `DPCSSYS_CR3_SUP_DIG_MPLLA_OVRD_IN_0`, which exposes supervisor/MPLLA override fields such as `MPLLA_EN`, `MPLLA_DIV5_CLK_EN`, `MPLLA_TX_CLK_DIV`, `OVRD_EN`, `MPLLA_V2I`, `MPLLA_STANDBY`, and `MPLLA_FREQ_VCO`.

Major visible register families include:

- CR2 RX adaptation control: `ADPT_CFG_0` through `ADPT_CFG_9`, reset controls, ATT/VGA/CTLE/DFE tap status registers, even/odd DFE data/error VDAC offsets, slicer controls, error slicer levels, DAC control selectors, and CR-bank address/data fields.
- CR2 RX statistic and scope logic: load values, data masks, match controls, statistic controls, sample counters, statistic counters 0-6, calibration compare clock control, match controls 2-5, statistic stop, and related valid/loss controls.
- CR2 MPHY and digital analog override/status fields: MPHY RX PWM and termination controls, TX/RX analog override outputs, TX equalization override fields, RX AFE/CTLE/scope/slicer/IQ/calibration controls, analog status, sigdet overrides, TX DCC DAC controls, and fast-start/loopback/JTAG-related override bits.
- CR2 lane analog TX/RX fields: TX override measurement, TX power, alternate bus, ATB, DCC, termination code/control/clock, TX misc/reserved registers, RX clocks, CDR/deserializer, slicer, power, squelch, calibration, ATB measurement/force, and RX reserved fields.
- CR2 raw memory and lane PCS/PMA/FSM/IRQ/TX/RX control fields: raw ROM/RAM common registers, PCS TX/RX override/input/output/status registers, adaptation acknowledge/FOM, TX pre/main/post direction fields, lane number, ATE override fields, RX equalization overrides, phase-2 calibration, FSM override/status/fast-mode flags, IRQ status/clear/mask bits, PMA lane/supervisor/TX/RX override and input fields, TX/RX FSM and OCLA controls.
- CR3 supervisor fields beginning at `dpcssys_cr3_rdpcstxcrind`: IDCODE low/high, reference clock override input, MPLLA/MPLLB divider and HDMI clock override inputs, and the start of MPLLA override input 0.

## Control Flow

This chunk has no direct control flow. It influences control flow indirectly through callers that include the DPCS 4.2.2 offset and shift/mask headers, then pass these constants to register read/modify/write helpers.

The typical consuming flow is:

1. A DPCS-aware display implementation includes `dpcs_4_2_2_offset.h` and `dpcs_4_2_2_sh_mask.h`.
2. Code selects a register offset such as `ixDPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_0` from the matching offset header.
3. It combines that register with field masks and shifts from this header to set, clear, extract, or poll individual hardware fields.
4. Hardware side effects then occur in DPCS PHY/lane state machines, adaptation logic, analog controls, PCS/PMA interfaces, IRQ reporting, or supervisor MPLL/reference-clock control.

Because this file is a macro API, the "call graph" is token-pasting and compile-time expansion rather than C symbol references. A bad mask or shift can make otherwise correct consumer code program the wrong bitfield.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state layout for DPCS CR2 lane and CR3 supervisor registers.
- Consumer-visible state includes RX adaptation state (`ASM1_DONE`, tap status, CTLE/VGA/ATT/DFE settings), RX statistic counters and match controls, analog TX/RX power/calibration/equalization/termination state, PCS/PMA override state, FSM command/status state, IRQ pending/clear/mask state, and MPLLA/MPLLB/refclk supervisor state.
- Several fields have explicit override enable/value pairs, for example `*_OVRD_VAL` plus `*_OVRD_EN`, or analog controls plus corresponding self-clear-disable bits. Consumers must preserve those pairings when constructing register updates.
- Many registers expose reserved-bit masks. These are part of the generated hardware contract: read/modify/write users should avoid accidentally setting reserved fields unless the hardware spec says otherwise.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` includes both `dpcs/dpcs_4_2_2_offset.h` and this `dpcs/dpcs_4_2_2_sh_mask.h`, making this header part of the DCN 3.1.5 display resource build.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`; it supplies the `ixDPCSSYS_*` register indices that pair with these masks and shifts.
- Neighbor DPCS variants such as `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_3_sh_mask.h`, and `dpcs_3_1_4_sh_mask.h` contain closely related generated field maps, but their formatting and sometimes mask width differ. This chunk should be treated as the DPCS 4.2.2-specific contract.
- Runtime consumers depend on AMD display register helper macros/functions that compose register offsets with masks and shifts for MMIO access. Those helpers are outside this header.
- Hardware behavior depends on the DPCS register specification/generator. The semantic meaning of field values beyond their names, bit positions, and masks is external to this chunk.

## Risks And Invariants

- Exact macro names are ABI-like within the driver source. Token-pasting register helpers and table initializers can fail to compile if a field name, register prefix, or suffix changes.
- Each `__SHIFT` value must match its `_MASK` bit range. Silent corruption here can redirect writes to neighboring fields, including reserved fields or override-enable bits.
- The visible registers are mostly 16-bit fields; masks are encoded as `L` constants but still describe low 16-bit layouts. Consumers should not infer 32-bit field width from the literal formatting.
- Reserved masks are numerous and intentional. Automated analysis should not treat them as unused API without checking generated-header consumers and read/modify/write preservation rules.
- Several control groups use paired value/enable bits (`OVRD_VAL`/`OVRD_EN`, clock pulse/self-clear-disable, IRQ/IRQ_CLR). Setting only one side can leave hardware in a forced, stale, or uncleared state.
- The chunk boundary is not register-aligned at either end. Local completeness checks will falsely report missing shifts for `DPCSSYS_CR2_LANEX_DIG_RX_DPLL_FREQ_BOUND_1` and missing masks for `DPCSSYS_CR3_SUP_DIG_MPLLA_OVRD_IN_0` unless they account for adjacent chunks.
- CR2 and CR3 address blocks have different register index spaces in the matching offset header. Cross-block reuse of a field macro with the wrong `ixDPCSSYS_*` register would compile but target the wrong hardware register.
- Generated formatting differs across DPCS revisions: some sibling headers use shorter mask literals such as `0x03FFL`, while this file often uses `0x000003FFL`. Mechanical comparisons must normalize numeric values before flagging differences.

## Unresolved Cross-Chunk References

- Lines before 62033 contain the complete shift definitions and register comment for `DPCSSYS_CR2_LANEX_DIG_RX_DPLL_FREQ_BOUND_1`; this chunk only includes its two masks.
- Lines after 64416 contain the remaining `DPCSSYS_CR3_SUP_DIG_MPLLA_OVRD_IN_0` masks, starting with `MPLLA_CAL_FORCE_MASK`, plus subsequent CR3 MPLLA/MPLLB supervisor registers.
- The matching `dpcs_4_2_2_offset.h` register indices are outside this requested chunk. Field masks here cannot be mapped to actual register addresses without that file.
- Actual read/write call sites are outside this generated header. The visible names show likely consumers for RX adaptation, analog PHY control, PCS/PMA, FSM, IRQ, and supervisor clock code, but this chunk alone does not identify every runtime path.
- The generated source database or hardware spec that explains field value encodings, reset values, access permissions, and reserved-bit policy is not present in this chunk.
