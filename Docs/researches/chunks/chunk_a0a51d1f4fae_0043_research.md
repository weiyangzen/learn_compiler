# Chunk Research: chunk_a0a51d1f4fae_0043

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 103254-105671

## Scope

This chunk is a generated DCN 4.1.0 shift/mask header slice for DPCSSYS CR1 lane and CR2 supervisor register fields. It contains only C preprocessor constants and register-name comments; there are no functions, structs, enums, storage objects, includes, conditionals, or executable statements.

The range starts inside `DPCSSYS_CR1_LANEX_DIG_RX_STAT_STAT_CTL0`, covers the remainder of many CR1 lane digital/analog/raw-lane field groups, crosses an `addressBlock: dpcssys_cr2_rdpcstxcrind` marker, and ends inside `DPCSSYS_CR2_SUP_DIG_MPLLA_ASIC_IN_2`.

Within this line range there are 2,164 `#define` lines: 1,080 `__SHIFT` definitions and 1,084 `_MASK` definitions, grouped under 252 visible comment lines. The count imbalance is expected for this chunk boundary: the first register group started before line 103254, while the final register group continues after line 105671.

## APIs And Data Defined

The exported API is the generated AMD register-field macro convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit position of a field within its register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for extracting or inserting that field.

Major register families visible in this chunk:

- `DPCSSYS_CR1_LANEX_DIG_RX_STAT_*`: RX statistic controls, sample counters, statistic counters 0-6, calibration comparator clock controls, pattern match controls, stop control, and counter valid/done bits.
- `DPCSSYS_CR1_LANEX_DIG_MPHY_RX_*`: MPHY RX PWM polarity, low-speed termination count, and PWM clock-stability count fields.
- `DPCSSYS_CR1_LANEX_DIG_ANA_*`: digital override/readback surfaces for TX analog control, TX termination code, TX EQ, RX analog control and power, RX VCO, RX calibration, RX DAC controls, AFE/CTLE/scope/slicer controls, IQ phase/sense/calibration enables, analog status, MPHY override, signal-detect override, and TX DCC DAC override.
- `DPCSSYS_CR1_LANEX_ANA_TX_*` and `DPCSSYS_CR1_LANEX_ANA_RX_*`: lane analog TX/RX controls for measurement, power override, alternate bus, ATB measurement, DCC DAC/control, termination code/control, clock overrides, miscellaneous analog knobs, VREG controls, RX clock/CDR/deserializer/slicer/power/squelch/calibration, ATB reference and measurement, VDAC range, CDR VREG, and RX VREG controls.
- `DPCSSYS_CR1_RAWLANEX_DIG_PCS_XF_*`: PCS cross-interface TX/RX override, PCS input/output, RX adaptation handshake/FOM/direction fields, lane number, reserved scratch fields, ATE override paths, RX EQ delta/IQ and termination controls, and RX phase-2 calibration fields.
- `DPCSSYS_CR1_RAWLANEX_DIG_FSM_*`: lane FSM override controls, memory/status monitors, fast-path calibration/adaptation bypass bits, common calibration status, fast flags, CR lock bits, TX DCC flags/status, OCLA enable bits, TX EQ update flag, RCAL status, and RX IQ phase offset.
- `DPCSSYS_CR1_RAWLANEX_DIG_IRQ_CTL_*`: individual RX/TX/adaptation/lane-mode/phase-2/loopback/DCC interrupt status, clear, and mask fields.
- `DPCSSYS_CR1_RAWLANEX_DIG_PMA_XF_*`: PMA lane/supervisor/TX/RX/MPHY override fields, PMA input status, lane RTUNE control, and RX adaptation override output.
- `DPCSSYS_CR1_RAWLANEX_DIG_TX_CTL_*` and `RX_CTL_*`: TX/RX FSM controls, clock control, DCC/offcan/adaptation continuous status, loss-of-signal mask, data-enable override, and OCLA fields.
- Late CR1 ATE and master-MPLL-loop groups: ATE RX/TX override variants, RX override readback, and extra TX override input fields.
- `DPCSSYS_CR2_SUP_DIG_*`: CR2 supervisor ID code, reference-clock overrides, MPLLA/MPLLB divided and HDMI clock overrides, MPLLA/MPLLB PLL override inputs, SSC peak/stepsize split fields, fractional-N quotient/remainder/denominator fields, charge-pump overrides, supervisor override input/output, prescaler override, level override, and the start of MPLLA ASIC input fields.

Most values are 16-bit masks with an `L` suffix. Many groups use paired value/enable conventions, such as `*_OVRD_VAL` plus `*_OVRD_EN`, or register values plus explicit override-enable bits.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated register-map order:

1. Finish the active CR1 lane RX statistic control group.
2. Define CR1 lane digital statistic, MPHY, and digital analog-override/readback fields.
3. Define CR1 lane analog TX/RX field layouts.
4. Define CR1 raw-lane PCS, FSM, IRQ, PMA, TX control, RX control, and ATE field layouts.
5. Switch to the CR2 `dpcssys_cr2_rdpcstxcrind` address block.
6. Define CR2 supervisor reference-clock, MPLLA/MPLLB, supervisor, prescaler, level, and partial MPLLA ASIC input field layouts.

Runtime sequencing is implemented by AMDGPU display code, firmware paths, and register helper macros that include this header. Those consumers combine these field constants with companion register offsets to perform MMIO or indirect register reads and writes.

## State And Data Effects

This header chunk has no direct side effects. It does not read or write hardware, allocate memory, mutate driver objects, or take locks.

The constants describe stateful hardware surfaces. If used by consumers, they affect how code programs or reads lane PHY and supervisor state, including RX statistics, analog override controls, calibration and adaptation state machines, TX/RX power and reset handshakes, interrupt status/clear/mask registers, PMA/PCS cross-interface overrides, PLL/clock-generation settings, spread-spectrum clocking, fractional-N PLL parameters, charge-pump settings, and supervisor-level reference/RTUNE/level controls.

State-sensitive patterns visible in this chunk include:

- Interrupt and clear fields, especially `*_IRQ`, `*_IRQ_CLR`, and mask groups, may have sticky or write-one-to-clear hardware semantics not represented by the macros.
- Override fields generally require coherent value and enable programming; setting only a value or only an enable bit can leave hardware under firmware/default ownership or force an unintended state.
- PLL and clock fields such as `MPLLA_*`, `MPLLB_*`, SSC peak/stepsize, fractional-N quotient/remainder/denominator, CP, prescaler, and clock-sync controls are timing-sensitive and depend on external sequencing.
- Calibration/status fields for DCC, RCAL, VCO, CDR, phase, adaptation, ATB, and statistic counters are meaningful only with the correct start, poll, stop, or clear sequence in consumer code.
- Reserved and `NC*` masks are defined as field metadata but should not be treated as safe programmable state without a hardware source.

## Dependencies

- The companion offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`, supplies register addresses or indirect selectors. This shift/mask file is not sufficient for register access by itself.
- DCN 4.0.1 display components include this header with the matching offset header, including `dmub/src/dmub_dcn401.c`, `dc/irq/dcn401/irq_service_dcn401.c`, `dc/gpio/dcn401/hw_translate_dcn401.c`, `dc/gpio/dcn401/hw_factory_dcn401.c`, `dc/resource/dcn401/dcn401_resource.c`, and `dc/clk_mgr/dcn401/dcn401_clk_mgr.c`.
- Register access helpers such as AMD display `REG_GET`, `REG_SET`, `REG_UPDATE`, generated `_SR` tables, and field-descriptor macros depend on exact token-pasted names and the `__SHIFT`/`_MASK` suffix convention.
- The values depend on AMD's generated register database for DCN 4.1.0 DPCSSYS CR1/CR2. This chunk does not independently validate the masks against silicon documentation.
- Real ownership and safe sequencing may involve firmware, DMUB, PHY training code, IRQ handlers, power management, and clock manager code outside this generated header.

## Risks And Invariants

- Macro spelling is part of the ABI between generated headers and token-pasting register helpers. Renaming a register, field, suffix, lane prefix, or CR1/CR2 component would break consumers or bind them to the wrong bitfield.
- Every complete field should have a matching `__SHIFT` and `_MASK` definition with aligned width. Chunk-local audits must account for the partial first and last groups.
- CR1 lane and raw-lane prefixes are semantically important. Reusing a CR1 `LANEX`, `RAWLANEX`, PCS, PMA, IRQ, or FSM field with the wrong offset table could program a different physical lane or interface.
- PLL, clock, reset, and power fields are high risk: one-bit mistakes can cause link-training failures, invalid clocking, stuck calibration, or unsafe analog override states.
- Interrupt status and clear fields are high risk because field layout alone does not encode access type. Consumer code must know whether fields are read-only, write-one-to-clear, self-clearing, level-sensitive, or edge-sensitive.
- Multiword values are split across registers, such as SSC peak/stepsize and fractional-N PLL parameters. Consumers must compose those values in the correct order and width.
- Repeated per-domain tables are easy to copy incorrectly. Similar names for `MPLLA` versus `MPLLB`, `OVRD_IN` versus `ASIC_IN`, TX versus RX, and PCS versus PMA need exact preservation.
- Reserved masks occupy large portions of many 16-bit registers. Writing through broad masks or treating reserved fields as normal knobs could alter undocumented hardware behavior.

## Unresolved Cross-Chunk References

- Lines before 103254 contain the comment and earlier shift definitions for `DPCSSYS_CR1_LANEX_DIG_RX_STAT_STAT_CTL0`; this chunk starts at the `SC_TIMER_MODE` and `SKIP_EN` shifts plus all masks for that group.
- The preceding `DPCSSYS_CR1_LANEX_DIG_RX_STAT_MATCH_CTL1` group and earlier CR1 lane statistic fields are outside this chunk.
- Lines after 105671 contain the remaining masks for `DPCSSYS_CR2_SUP_DIG_MPLLA_ASIC_IN_2` and continue into `DPCSSYS_CR2_SUP_DIG_MPLLA_ASIC_IN_3` and later CR2 supervisor fields.
- Sibling CR0/CR2/CR3 lane or raw-lane blocks outside this range are needed to compare whether field layouts are identical across lanes or links.
- The matching offset definitions, generated register tables, and all code that sequences PHY, PCS, PMA, PLL, IRQ, and supervisor programming are outside this chunk.
- The file-level license, include guard, earlier address blocks, later address blocks, and final header close are outside this requested line range.
