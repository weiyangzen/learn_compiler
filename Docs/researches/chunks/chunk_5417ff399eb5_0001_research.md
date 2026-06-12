# Chunk Research: chunk_5417ff399eb5_0001

Source path: `sources/linux/include/linux/mfd/arizona/registers.h`
Line range: 1-4706

## Scope

This chunk covers the start of the Arizona MFD register definition header. It contains the SPDX/license banner, the `_ARIZONA_REGISTERS_H` include guard, a large register-address map, and the beginning of the generated field-definition map.

The visible API is entirely preprocessor constants. There are no functions, structs, enums, executable statements, or local include directives. Within lines 1-4706 there are 3,499 `#define` lines and 297 visible register field grouping comments. The register-address section runs from low control/status registers through DSP4 register blocks. The field-definition section starts at line 1190 and continues through part of `R1526 (0x5F6) - SLIMbus TX Channel Enable`; the chunk ends at `ARIZONA_SLIMTX4_ENA_SHIFT`, so the rest of that register's field macros continue in the next chunk.

## APIs And Data Contract

The header exports two related C preprocessor APIs:

- Register address constants named `ARIZONA_<BLOCK_OR_REGISTER>` mapped to numeric register offsets, such as `ARIZONA_SOFTWARE_RESET`, `ARIZONA_SYSTEM_CLOCK_1`, `ARIZONA_AIF1_BCLK_CTRL`, `ARIZONA_SLIMBUS_RX_CHANNEL_ENABLE`, and DSP control/status registers.
- Field constants named `ARIZONA_<FIELD>`, `ARIZONA_<FIELD>_MASK`, `ARIZONA_<FIELD>_SHIFT`, and `ARIZONA_<FIELD>_WIDTH`. Single-bit fields often have both a raw bit constant and mask/shift/width metadata; multi-bit fields usually expose mask/shift/width only.

Consumers use these names with regmap, ASoC component helpers, MFD IRQ handling, regulator drivers, and codec-specific register tables. The address constants identify registers for reads, writes, cache tables, volatility tables, and DAPM/control metadata. The field constants define how callers update individual bits through masks and shifts.

The contract is textual and numeric. A macro rename breaks compile-time users; a wrong mask, shift, width, or address silently targets the wrong hardware state. Repeated generic field macros such as `ARIZONA_IN_VU` and `ARIZONA_OUT_VU` are intentionally reused across many channel registers with the same bit position.

## Register Address Families

The address map in this chunk covers these visible hardware areas:

- Device/control interface: software reset, device revision, SPI/I2C configuration/status, write sequencer controls/PROM, wake and sequence controls.
- Signal generators and effects: tone generator, PWM drive, comfort noise generator, haptics, DRE/EDRE, DAC AEC, noise gate, PDM speaker controls, DAC compensation.
- Clocking and rate management: 32 kHz clock, system clock, sample-rate registers and status, async clock/rates, output clocks, rate estimator, dynamic frequency scaling, FLL1/FLL2 control/synchronizer/spread-spectrum/GPIO clock blocks.
- Power and detection: mic charge pump, LDO1/LDO2, mic bias controls, headphone short/flywheel status, accessory/headphone/mic/jack detection, isolation control.
- Audio I/O: input enables/rates/volumes/HPF/analog/DMIC controls, output enables/status/rates/path config/volumes/noise-gate source selection.
- Digital audio interfaces: AIF1, AIF2, AIF3 BCLK, TX/RX pins, rate, format, BCLK rate, frame slot controls, channel enables, and force-write registers.
- Digital routing and processing: mixer input source/volume banks for PWM, mic/noise, outputs, AIF TX, SLIMbus TX, SPDIF TX, EQ, DRC, HPLP, DSP, ASRC, and ISRC paths.
- GPIO/IRQ and processing blocks: GPIO controls, pad controls, interrupt/IRQ/AOD status and masks, EQ/DRC/HPLPF/ASRC/ISRC controls, ANC/FCL/FCR coefficient ranges, and DSP1-DSP4 control/DMA/status/scratch registers.

## Field Definition Families

The field-definition section covers register fields from `R0` through the start of `R1526`. Key groups include:

- Reset and interface fields: software reset device ID, revision ID, SPI/I2C auto-increment, busy status, write sequencer start/abort/enable/current index/default-load/PROM write fields.
- Sequencing and wake fields: wake edges for jack detect, GP5, and MICD clamp; write-sequencer trigger enables; spare triggers; sample-rate and always-on trigger sequence address fields.
- Generators and haptics: tone/PWM rates, enable/override bits, levels, comfort noise rate/gain/enable, haptics one-shot control/status and phase intensity/duration fields.
- Clocking and FLLs: 32 kHz/system/async clock source/frequency/enable fields, sample-rate programming/status, output clock dividers/selectors, rate estimator controls, FLL1/FLL2 N/theta/lambda/fratio/outdiv/ref/sync/spread-spectrum/GPIO divider fields.
- Power and analog detection: charge-pump and LDO enable/discharge/bypass/voltage fields, mic-bias voltage/rate/fast/enable fields, headphone short/flywheel status, accessory mode/source, headphone impedance measurement, MICD configuration/result/status, jack detect enables.
- ADC/input path: input channel enables, input rate/ramp/HPF, IN1-IN4 HPF/OSR/DMIC supply/mode/single-ended/PGA volume fields, ADC digital mute/volume/update fields, and DMIC delay controls.
- DAC/output path: OUT1-OUT6 enables/status, output rate/ramp, output low-power/OSR/mono/ANC/PGA fields, DAC mute/volume/update fields, volume limits, and noise-gate source fields.
- DRE/EDRE and speaker/output protection: DRE channel enables/control thresholds, EDRE threshold enables, AEC loopback, noise gate hold/threshold/enable, PDM speaker mute/format controls, headphone short-circuit enables, DAC/AEC compensation fields.
- AIF/SPDIF/SLIMbus: AIF1/AIF2/AIF3 BCLK polarity/force/master/frequency, TX/RX LRCLK controls, rate/format/BCLK-per-frame, slot word length/slot length/channel slot assignment, TX/RX enables, force-write bits, SPDIF control/channel-status fields, SLIMbus framer gear, SLIMbus RX/TX rates, and the start of SLIMbus RX/TX channel enable fields.

## Control Flow

This chunk defines no local control flow. Runtime behavior is created by consumers that include this header and use the constants in register operations. A typical path is:

1. A codec, MFD, IRQ, regulator, or platform driver selects an Arizona register address macro.
2. The driver computes a value or mask using visible field constants.
3. The driver calls regmap or ASoC helper APIs to read, write, or update bits.
4. Hardware state changes in the selected Arizona codec block.

The header does not encode sequencing, delays, polling rules, read-only/write-one-to-clear semantics, cacheability, volatility, or reset values. Those behaviors live in chip tables and drivers such as Arizona MFD core/IRQ code, codec drivers, and regulator drivers.

## State And Semantics

The state represented here is hardware register layout, not software-owned storage. Address macros point into the Arizona register map, and field macros describe bit locations inside 16-bit register values. Many names imply direct hardware state:

- `*_ENA`, `*_MUTE`, `*_BYPASS`, `*_DISCH`, `*_START`, `*_ABORT`, `*_FRC_WR`, and `*_CTRL_UPD` are control bits with likely hardware side effects.
- `*_STS`, `*_BUSY`, `*_DONE`, `*_VALID`, and output/input enable status fields are readback/status fields.
- `*_RATE`, `*_SRC`, `*_DIV`, `*_FREQ`, `*_VOL`, `*_LVL`, `*_THETA`, `*_LAMBDA`, and `*_SLOT` fields carry multi-bit configuration values.
- The AIF and SLIMbus enable/rate/slot fields describe digital audio transport state; they interact with DAI setup in codec drivers.
- Power, FLL, clock, mic-bias, LDO, headphone-detect, and MICD fields likely have ordering constraints that are not visible in this header.

Some constants are variant-specific or duplicated. For example, `WM8998_HP_RATE_*` appears alongside generic `ARIZONA_HP_RATE_*`, and `R1088 (0x440) - DRE Enable` has both generic and WM8998-specific field layouts. Consumers must select fields compatible with the active chip.

## Dependencies

Visible direct dependencies are minimal: this chunk has only a header guard and preprocessor definitions. Functional dependencies are external:

- Linux regmap APIs and register cache/volatility tables consume the address constants.
- ASoC codec drivers including `arizona.c`, `wm5102.c`, `wm5110.c`, `wm8997.c`, `wm8998.c`, and `cs47l24.c` consume clock, DAI, mixer, input/output, and volume fields.
- MFD drivers such as `arizona-core.c`, `arizona-irq.c`, and chip table files use reset, interrupt, status, readable/volatile, and default register definitions.
- Regulator drivers such as `arizona-ldo1.c` and `arizona-micsupp.c` use LDO, mic-supply, and power-control constants.
- Platform quirk code may use the same register definitions for board-specific Arizona setup.

The field definitions depend on the earlier address constants in the same file for their register context. The next and previous chunks are needed for the complete header guard closure, later field definitions, and any constants after `R1526`.

## Risks And Edge Cases

- The file is large and mechanically structured; manual edits to one constant can compile cleanly while corrupting hardware behavior.
- Address constants and field constants are both global preprocessor names. Duplicate definitions with identical values are tolerated by the preprocessor, but changing one reused macro such as `ARIZONA_IN_VU` or `ARIZONA_OUT_VU` affects many channel-specific users.
- Variant-specific fields are mixed into the same header. Using a WM8998-only field layout on another Arizona-family part can program the wrong bits.
- Several hardware areas exposed here require sequencing not encoded by the macros: FLL programming, system/async clock switching, write sequencer start/abort, LDO/mic-bias/charge-pump control, headphone and microphone detection, DRE/EDRE, AIF slot setup, and SLIMbus channel enables.
- Register comments and field comments are generated metadata, not type safety. There are no compile-time assertions that masks match widths and shifts or that values passed by consumers fit inside the field width.
- The chunk ends mid-register: `ARIZONA_SLIMTX4_ENA_WIDTH`, `SLIMTX3` through `SLIMTX1`, and subsequent SLIMbus port-status fields are not visible in this range.

## Unresolved Cross-Chunk References

- The next chunk is required to complete `R1526 (0x5F6) - SLIMbus TX Channel Enable`; this chunk stops after `ARIZONA_SLIMTX4_ENA_SHIFT`.
- The next chunk is also required for `R1527 (0x5F7) - SLIMbus RX Port Status`, `R1528 (0x5F8) - SLIMbus TX Port Status`, mixer field definitions, interrupt field definitions, DSP field definitions, and the closing `#endif`.
- Runtime interpretation of address macros depends on chip-specific regmap defaults, readable/volatile ranges, and reset values in Arizona table files outside this header.
- Runtime sequencing and safety rules for clocks, FLLs, power rails, DAI setup, detection blocks, and SLIMbus/SPDIF transports are defined by driver code and hardware documentation outside this chunk.
- The authoritative generator or hardware register specification for this header is not visible in the requested range, so semantic details beyond names, comments, masks, shifts, and widths remain externally defined.
