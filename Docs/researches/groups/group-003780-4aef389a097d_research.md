## `sources/bpf-next/include/linux/mfd/rohm-bd718x7.h`
Defines the BD71837/BD71847 PMIC register map, regulator indices, voltage-selector sizes, IRQ bits, and power/reset state fields. Key symbols are the shared `BD718XX_REG_*` addresses, per-chip voltage table sizes/masks (`BD71837_*`, `BD71847_*`), regulator IDs, and power-button/poweroff timing enums used by MFD, regulator, and power-key/reset flows. Dependencies are `regmap` plus `rohm-generic.h`; risk is high coupling to datasheet bit layouts, especially mixed shared/per-chip registers and reused bit values across different status/mask registers.

## `sources/bpf-next/include/linux/mfd/rohm-bd72720.h`
Large definition header for BD72720, covering regulator IDs, a very dense IRQ namespace, and two logical register spaces split by I2C address (`0x4b` common PMIC, `0x4c` charger/measurement). Important integration points are the reordered IRQ enum for regmap-irq/device-tree friendliness, `BD72720_I2C4C_ADDR_OFFSET` for virtualizing the second address into one register namespace, and GPIO/RTC/charger/meter register blocks. Main risk is maintenance complexity: duplicated bit positions across many interrupt status bytes and mixed inline `#define`s inside enums make off-by-one and source-register mismatches easy.

## `sources/bpf-next/include/linux/mfd/rohm-bd957x.h`
Provides BD957x/BD9576 regulator IDs, main/sub-IRQ register definitions, voltage tuning register/mask constants, and watchdog/power-trigger register addresses. The long comment explains a nontrivial IRQ model: only main IRQ bits are exposed generically, while sub-drivers must inspect sub-status registers and may temporarily disable IRQs to avoid level-triggered interrupt storms (`IRQS_SILENT_MS`). Study note: this file encodes policy as much as register layout; consumers must understand the IRQ semantics, not just the addresses.

## `sources/bpf-next/include/linux/mfd/rohm-bd96801.h`
Register/IRQ definition header for BD96801 with watchdog, PMIC state, lock/unlock, ERRB/INTB interrupt register windows, and flattened IRQ enums for each fault source. Important symbols are the split between physical lines (`INTB`, `ERRB`), the mask bits for system/buck/LDO faults, and `BD96801_MAX_REGISTER` for regmap bounds. Risk centers on sparse per-register bit usage: LDO INTB blocks only use selected bits, so generic loops must not assume contiguous mappings.

## `sources/bpf-next/include/linux/mfd/rohm-bd96802.h`
Defines BD96802 IRQ numbers only, intentionally reusing BD96801 register and mask definitions because BD96802 is a reduced-function derivative. Integration role is ABI cleanup: it avoids gaps in interrupt numbering for a part with fewer bucks/LDOs while keeping common low-level register handling elsewhere. Risk is silent divergence if BD96802 hardware later deviates from BD96801 beyond IRQ topology, since this header assumes register/mask compatibility.

## `sources/bpf-next/include/linux/mfd/rohm-generic.h`
Shared ROHM PMIC support header with chip-type IDs, a generic `{device, regmap}` wrapper, DVS level bit definitions, and `struct rohm_dvs_config` describing per-power-state voltage/on masks. The exported helpers gate on `CONFIG_REGULATOR_ROHM`, so callers must handle build-time absence. This is the cross-chip contract tying DT-provided regulator state data to concrete register programming; risk is that wrong `level_map` or mask wiring can misprogram suspend/idle/run voltages across multiple PMIC families.

## `sources/bpf-next/include/linux/mfd/rohm-shared.h`
Tiny shared RTC mask header for BD70528/BD71828-style date/time/alarm fields. It centralizes BCD field masks and the alarm-enable mask used by RTC drivers. Low risk, but any mismatch here propagates to RTC encoding/decoding across multiple drivers.

## `sources/bpf-next/include/linux/mfd/rsmu.h`
Core interface for Renesas SMU devices, defining max I/O counts, supported device IDs in `enum rsmu_type`, and `struct rsmu_ddata` carrying `dev`, `regmap`, mutex, type, and current page. Integration role is as shared context for I2C/SPI subdevices needing serialized multi-step access. Risk is page-sensitive access: callers must honor `lock` and `page` semantics or register operations can bleed across device pages.

## `sources/bpf-next/include/linux/mfd/rt5033-private.h`
Private RT5033 MFD header with full charger/LED/PMIC/fuel-gauge register maps, bit masks, translated electrical limits, and user-visible strings. Important symbols include charger state/control masks, voltage/current min/step/max constants, separate fuel-gauge register enum, and PMIC IRQ bits. It is effectively the datasheet-to-code translation layer; risk is that unit annotations vary by domain (`uV`, `uA`, raw fields), so conversion bugs are easy if drivers mix raw selectors with physical values.

## `sources/bpf-next/include/linux/mfd/rt5033.h`
Public RT5033 core header exposing regulator IDs and `struct rt5033_dev` with `regmap`, IRQ chip data, IRQ number, and wakeup flag. Dependencies are I2C/regmap/regulator consumer headers, reflecting its role as the common object shared by charger/regulator/fuel subdrivers. Minimal risk here; the main point is stable shared device state.

## `sources/bpf-next/include/linux/mfd/rz-mtu3.h`
Defines Renesas RZ MTU3 timer register offsets, per-channel/shared register access API, channel ownership helpers, and core/channel data structures. Important pieces are the special-case MTU5 register layout, shared-reg offsets, inline `rz_mtu3_request_channel()` arbitration, and typed read/write helpers for 8/16/32-bit channel/shared access. Integration risk is concurrency and channel topology: users must request/release channels correctly and respect that MTU5 differs materially from other channels.

## `sources/bpf-next/include/linux/mfd/samsung/core.h`
Common Samsung PMIC core header with voltage/step macros, device-type enum, shared `sec_pmic_dev`, platform-data structs, regulator metadata, and opmode definitions. It ties DTS/board data to regulator drivers via arrays for regulators, GPIO DVS tables, ramp settings, and shutdown/warm-reset policy flags. Risk is legacy platform-data density: many fields are optional or chip-specific, so drivers must carefully validate which knobs apply to the selected `device_type`.

## `sources/bpf-next/include/linux/mfd/samsung/irq.h`
Central interrupt numbering/mask header for many Samsung PMIC families (`S2MPA01`, `S2MPG10/11`, `S2MPS11/14`, `S2MPU02/05`, `S5M8767`). It encodes per-chip IRQ enums in register order and colocates raw mask macros beside them, which is useful for regmap-irq tables and status decoding. The obvious risk is namespace size and heterogeneity: similar event names do not imply identical bit positions or register groupings across chips.

## `sources/bpf-next/include/linux/mfd/samsung/rtc.h`
Shared Samsung RTC register/bit definitions spanning older S5M devices, S2MPS parts, and newer S2MPG10. Important symbols are the per-family register enums, RTC/alarm status bits, update-request bits, 12/24-hour flags, and watchdog/sudden-power-loss related fields like WTSR/SMPL. Integration role is glue for RTC drivers and PMIC reset logic; risk comes from family-specific update semantics (`AUDR`, `WUDR`, `RUDR`) that look similar but differ by chip.

## `sources/bpf-next/include/linux/mfd/samsung/s2mpa01.h`
Defines S2MPA01 register addresses, regulator IDs, selector masks, enable encoding, and ramp-control shifts. It is the register contract for regulator and MFD drivers, especially around `B*CTRL*`, LDO control blocks, DVS pointer/data registers, and buck ramp configuration. Risk is typical selector math: `*_N_VOLTAGES` assume dense selector spaces, so consumers must not use them for chips/rails with sparse voltage tables unless they map raw selectors carefully.

## `sources/bpf-next/include/linux/mfd/samsung/s2mpg10.h`
Extensive S2MPG10 header partitioned into common, PMIC, and meter register spaces plus regulator IDs and some control field definitions. Notable integration points are the explicit register-type segmentation (`0x000`, `0x100`, `0xa00` conceptual spaces), large sequencing/control tables, `PCTRLSEL` external-control mux options, and meter data register ranges. Risk is scale: this file is effectively a memory map specification, so table-driven drivers are preferable; hand-coded offsets are likely to drift.

## `sources/bpf-next/include/linux/mfd/samsung/s2mpg11.h`
Parallel to `s2mpg10.h` but for S2MPG11, with common/PMIC/meter register blocks, external control selections, and regulator IDs including buck-boost and extra bucks. Key differences are the smaller common interrupt source mask, different PMIC topology, and NTC meter/warning register regions. Study note: similar naming to S2MPG10 hides meaningful layout differences; reuse should be parameterized, not assumed.

## `sources/bpf-next/include/linux/mfd/samsung/s2mps11.h`
S2MPS11-specific register map, regulator IDs, selector masks, voltage-table sizes, PWRHOLD bit, and ramp-control shifts. Important symbols include distinct voltage-count macros for specific buck groups (`BUCK12346`, `BUCK5`, `BUCK7810`, `BUCK9`) showing that not all bucks share the same selector space. Main risk is grouping assumptions: regulator code must dispatch per-buck characteristics correctly.

## `sources/bpf-next/include/linux/mfd/samsung/s2mps13.h`
Register and regulator definition header for S2MPS13, with relatively little policy beyond a default buck ramp delay and a warm-reset inhibit mask (`WRSTBI`). Integration role is straightforward mapping for regulator/RTC/MFD drivers. Risk is understated datasheet ambiguity: the comment explicitly says ramp control is assumed default because the register is unspecified.

## `sources/bpf-next/include/linux/mfd/samsung/s2mps14.h`
S2MPS14 register and regulator definitions plus selector masks, enable encodings, start selectors, and default ramp delay. The important behavior detail is the distinction between normal enable, PWREN-controlled suspend enable, and external-control mode through the same enable field. Risk is misinterpreting `ENABLE_SHIFT` values as simple on/off bits when they are multi-state policy encodings.

## `sources/bpf-next/include/linux/mfd/samsung/s2mps15.h`
S2MPS15 register map and regulator ID list with basic selector/enable macros. Compared with other Samsung PMIC headers, this one is intentionally lean and leaves most behavior to drivers. Risk is low in the header itself; consumers still need per-rail voltage tables elsewhere because raw mask definitions alone do not encode electrical ranges.

## `sources/bpf-next/include/linux/mfd/samsung/s2mpu02.h`
S2MPU02 header defining registers, regulator IDs, detailed electrical min/step/start selectors for several buck/LDO groups, suspend-control encoding, and ramp shift fields. Important integration details are the distinct voltage models for buck groups and the DVS programming registers (`DVSSEL`, `DVSPTR`, `DVSDATA`). Risk is mixed fixed-point electrical metadata: several rails use unusual minima like `1081250`, so arithmetic should avoid implicit decimal assumptions.

## `sources/bpf-next/include/linux/mfd/samsung/s2mpu05.h`
S2MPU05 register map and regulator definitions plus enable timing constants, voltage minima/steps, ramp delay, and selector masks. The per-rail enable-time constants are notable because they often feed regulator framework timing requirements rather than mere register programming. Risk is that multiple LDOs have split control registers (`L9CTRL1/2`, etc.), so naive “one register per regulator” abstractions will fail.

## `sources/bpf-next/include/linux/mfd/samsung/s5m8767.h`
Defines S5M8767 registers, regulator IDs, enable control encoding, and DVS buck ramp raw values. Important symbols are the multi-register DVS banks for BUCK2/3/4, `ENCTRL_USE_GPIO` for external control, and the raw ramp enum that already matches hardware values in mV/us terms. Integration role is strong in dynamic voltage scaling and GPIO-controlled rails; risk is confusing raw ramp codes with abstract step indices.

## `sources/bpf-next/include/linux/mfd/sc27xx-pmic.h`
Single-function public header exposing `sprd_pmic_detect_charger_type()`. It is a narrow MFD-to-power-supply interface for charger-type detection. Risk is ABI exposure without contextual types/constants here; callers must already know the charger enum contract from elsewhere.

## `sources/bpf-next/include/linux/mfd/si476x-core.h`
Primary SI476x core interface with device state, locking/wait queues, power-state model, frequency conversion helpers, command argument/report structs, command prototypes, and property IDs. Important dependencies include V4L2, MFD core, regulators, kfifo, and platform/report headers; the core object coordinates radio/codec cells, asynchronous CTS/STC handling, RDS draining, and diversity mode. Risks are concurrency-heavy: command serialization, mixed IRQ/polling behavior, and unit conversion between Hz, 10/1 kHz command units, and V4L2’s 62.5 Hz scale.

## `sources/bpf-next/include/linux/mfd/si476x-platform.h`
Platform/configuration header for SI476x pinmux, power-up parameters, diversity role, I2C addresses, and mode-selection enums. It translates board wiring and boot-mode policy into structured arguments used by `POWER_UP` and pin-configuration commands. Study note: many enum values are literal firmware protocol encodings, so they are not arbitrary Linux-side enums and should be preserved verbatim.

## `sources/bpf-next/include/linux/mfd/si476x-reports.h`
Packed report-layout definitions for signal quality, ACF, AGC, and RDS block counts returned by SI476x commands. Integration role is binary ABI decoding between device responses and driver/V4L2 logic. Risk is structure packing and signedness: fields mix `__u8`, `__s8`, and `__u16`, so any parsing/copying assumptions must match the wire format exactly.

## `sources/bpf-next/include/linux/mfd/sky81452.h`
Minimal platform-data header for SKY81452, exposing only regulator init data. Its role is to pass regulator framework constraints into the MFD child setup. Very low complexity; legacy board-file style API is the main thing to note.

## `sources/bpf-next/include/linux/mfd/stm32-lptimer.h`
Register offsets, bitfields, hardware capability fields, and shared parent data for STM32 low-power timers. Important symbols are the MP25-specific extended registers, encoder/capture-compare capability detection bits, and `struct stm32_lptimer` holding clk/regmap/capability metadata for child drivers. Risk is SoC-version variation: some bit definitions combine multiple variants, so drivers must gate behavior using `version`, `has_encoder`, and `num_cc_chans`.

## `sources/bpf-next/include/linux/mfd/stm32-timers.h`
Comprehensive STM32 general-purpose timer register/bitfield header plus parent DMA/IRQ abstractions and a DMA burst-read helper API. It defines low-level timer semantics, DMA channel IDs, IRQ topology, and `struct stm32_timers`/`stm32_timers_dma` shared by PWM/counter/capture children. Main risk is breadth: many macros assume specific channel numbering and advanced-timer capabilities, so consumers must consult hardware capability registers (`HWCFGR*`, `IPIDR`) instead of assuming every timer supports every field.

## `sources/bpf-next/include/linux/mfd/stmfx.h`
Register map and shared state for the STMFX multifunction expander, covering global control, IRQ routing, GPIO blocks, and function enablement. Important pieces are `enum stmfx_irqs`, `enum stmfx_functions`, `struct stmfx`, and the exported function enable/disable helpers used by child drivers. Risk centers on suspend/resume and IRQ state caching: the struct stores backup copies and an `irq_src` cache, so bus-lock correctness matters.

## `sources/bpf-next/include/linux/mfd/stmpe.h`
Core STMPE MFD header with common ADC/touchscreen register helper macros, block/part enums, variant register-index indirection, master device state, and exported read/write/enable helpers. The `regs` indirection table is central: variant drivers must translate logical register roles into part-specific addresses through `STMPE_IDX_*`. Risk is variant complexity; generic code that skips the indirection layer will break on parts with relocated registers.

## `sources/bpf-next/include/linux/mfd/stpmic1.h`
STPMIC1 PMIC register map with control/status/interrupt blocks, voltage field masks, pull-down/reset masks, and the shared `struct stpmic1`. It encodes both regulator programming and PMIC-global behaviors like software power-off, VIN low detection, boost/OTG control, and PONKEY shutdown timing. Risk is that many masks are register-wide policy fields rather than single-rail controls, so child drivers must coordinate writes through regmap instead of blind bit setting.

## `sources/bpf-next/include/linux/mfd/stw481x.h`
Small shared header for STw481x exposing a few cross-driver registers/bitfields and the core `{i2c_client, regmap}` state struct. The prominent register is `STW_CONF1`, which mixes VMMC voltage selection, powerdown, monitoring, and warning bits used by multiple subdrivers. Risk is register sharing: unrelated child drivers may touch the same bytes, making regmap update_bits discipline essential.

## `sources/bpf-next/include/linux/mfd/sun4i-gpadc.h`
Sunxi GPADC core register/bitfield header with control, FIFO/IRQ, temperature, and touchscreen-related definitions plus the parent device struct. Important integration points are SoC-specific variants of `CTRL1` channel-selection semantics, shared IRQ identifiers for FIFO/temp, and the autosuspend delay constant. Risk is variant drift: macros with similar names differ between sun4i/sun6i/sun8i, so drivers must pick the right set per compatible.

## `sources/bpf-next/include/linux/mfd/sy7636a.h`
Definitions for the SY7636A power chip, mainly VCOM adjustment, operation mode, thermistor, and fault/status registers. The header also gives raw-to-physical conversion helpers via masks/shifts/scaling constants (`VCOM_ADJUST_CTRL_SCAL`). Risk is precision/sign interpretation around VCOM: only raw-field metadata is present, so consumers must handle polarity and scaling carefully.

## `sources/bpf-next/include/linux/mfd/syscon.h`
Public syscon lookup API for converting DT nodes/phandles/compatibles into shared `regmap`s, with stubs when `CONFIG_MFD_SYSCON` is disabled. This is infrastructure, not a device header: it enables unrelated drivers to share memory-mapped system-control blocks via regmap. Risk is error-handling variation: disabled-config stubs return `ERR_PTR(-ENOTSUPP)` or `NULL` depending on function, so callers must use the right probe pattern.

## `sources/bpf-next/include/linux/mfd/syscon/atmel-matrix.h`
Atmel MATRIX/EBI syscon register and bit definitions spanning several SoC families, plus helpers for master/slave config and chip-select assignment fields. Integration role is board/SoC setup for bus arbitration, TCM sizing, DDR/EBI configuration, USB pull-up, and IO voltage selection. Risk is family-specific register offsets: macros are grouped per SoC, so code must not mix offset bases across generations.

## `sources/bpf-next/include/linux/mfd/syscon/atmel-mc.h`
Older Atmel memory-controller/syscon register definitions for MC, EBI, SMC, SDRAMC, and burst flash controller. It is purely low-level layout and bitfield documentation used by memory-controller or board-init code. Study note: some macros appear malformed (`x` used instead of `n` in a few helper macros), which suggests consumers may avoid them or define local alternatives; that is a maintenance hotspot.

## `sources/bpf-next/include/linux/mfd/syscon/atmel-smc.h`
Higher-level Atmel SMC/HSMC timing/configuration API with register offset macros, mode/timing bitfields, `struct atmel_smc_cs_conf`, and helpers to build/apply/read chip-select timing configs through regmap. Integration role is strong: NAND/SMC consumers use this as a structured timing programming interface rather than open-coding register words. Risk is timing-unit interpretation; callers must pass cycle counts that already reflect clock timing calculations.

## `sources/bpf-next/include/linux/mfd/syscon/atmel-st.h`
System Timer syscon register/bit definitions for AT91-style ST blocks, covering watchdog, periodic interval timer, realtime timer, alarm, and interrupt masks. The header is straightforward infrastructure for clocksource/watchdog/RTC-adjacent code. Low risk beyond normal bitfield correctness.

## `sources/bpf-next/include/linux/mfd/syscon/clps711x.h`
Bit definitions for CLPS711X system control/status registers. It exposes many board/SoC wiring controls and status flags, including keyboard scan, timers, LCD/serial/IR control, ADC clock selection, wake/reset flags, UART FIFO flags, and version IDs. Integration role is broad syscon usage; risk is that many macros encode raw positions without type safety, so read-modify-write bugs are easy in shared registers.

## `sources/bpf-next/include/linux/mfd/syscon/imx6q-iomuxc-gpr.h`
Massive i.MX6 IOMUXC GPR register/bit definition header for audio clock muxing, PCIe/SATA tuning, LVDS/MIPI/HDMI muxes, QoS, ENET clocking, and SoC-specific extensions. This is a shared hardware control surface used by display, PCIe, Ethernet, SATA, audio, and debug-related drivers. Risk is extremely high semantic density: many fields are SoC- or speed-grade-specific and encode analog tuning values, so callers must use only the subset documented for their exact variant.

## `sources/bpf-next/include/linux/mfd/syscon/imx7-iomuxc-gpr.h`
i.MX7 equivalent GPR register definition header with offsets and a smaller set of control bits for ENET, CSI muxing, and PCIe PHY status/configuration. Integration role is again shared syscon access for peripheral drivers. Lower complexity than the i.MX6 header, but the same variant-sensitivity applies.

## `sources/bpf-next/include/linux/mfd/syscon/xlnx-vcu.h`
Simple register offset list for the Xilinx VCU syscon block, covering encoder/decoder enable, color depth/range, frame sizes, clocking, status, and gasket init. It is an address map header for VCU control drivers. Risk is typo-level only (`VCU_ECODER_ENABLE` spelling); consumers rely on exact offsets.

## `sources/bpf-next/include/linux/mfd/tc3589x.h`
Shared header for Toshiba TC3589x MFD with block IDs, reset bits, keyboard/GPIO register maps, internal IRQ numbering, device state, and raw reg access helpers. It supports keypad and GPIO child drivers, with platform data selecting enabled blocks. Risk comes from heavy register sharing and legacy IRQ-base style integration (`irq_base` plus `irq_domain` coexist).

## `sources/bpf-next/include/linux/mfd/ti-lmu-register.h`
Register map and field definitions for multiple TI LMU devices (`LM3631`, `LM3632`, `LM3633`, `LM3695`, `LM36274`). Important patterns are per-chip max-register constants, backlight mode/current/brightness fields, bias regulator control bits, and fault/monitor registers. Integration role is table-driven support across related chips; risk is name similarity across parts despite different register layouts.

## `sources/bpf-next/include/linux/mfd/ti-lmu.h`
Public TI LMU core header with device IDs, max-current enum, regulator IDs for bias/boost outputs, notifier event ID, and shared `struct ti_lmu`. It connects MFD core, GPIO enable handling, and child notification for monitor completion. Risk is small; consumers mainly need the right chip ID and output ID mapping.

## `sources/bpf-next/include/linux/mfd/ti_am335x_tscadc.h`
AM335x TSC/ADC MFD core header with register offsets, packed bitfield-builder macros, timing/clock constants, feature descriptors, shared device state, and helper APIs for sequencing control. Important symbols include step configuration/delay field macros, FIFO IRQ bits, `TOTAL_STEPS`, `IDLE_TIMEOUT_MS`, and the combined touchscreen/ADC arbitration fields in `struct ti_tscadc_dev`. Risk is synchronization-heavy: ADC and touchscreen share the sequencer, so `reg_se_cache`, wait queues, and flags are part of the correctness contract.

## `sources/bpf-next/include/linux/mfd/tps6105x.h`
Shared TPS6105x header with register encodings, runtime mode enum, platform data, and core device struct. The chip can act as torch/flash or voltage regulator, and the mode is platform-selected rather than runtime-reconfigurable, which shapes MFD child creation. Risk is mixed semantic reuse of register fields across modes; drivers must interpret the same registers differently depending on `enum tps6105x_mode`.
