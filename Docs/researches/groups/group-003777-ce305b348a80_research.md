## `sources/bpf-next/include/linux/mfd/max77843-private.h`
- Purpose: private register/bitfield map for the MAX77843 MFD, covering topsys, haptic, LED, charger, fuel-gauge, MUIC, and shared interrupt routing.
- Important symbols: per-function I2C slave addresses (`I2C_ADDR_*`), register enums (`max77843_*_reg`), logical IRQ enums (`max77843_irq`, `max77843_irq_muic`), and many masks/shifts for charger current limits, MUIC cable detection, switch routing, and SAFEOUT control.
- Dependencies/integration: includes `linux/i2c.h` and `linux/regmap.h`; meant for internal drivers that use regmap/I2C to decode status and program sub-blocks of one PMIC.
- Risks: heavy macro usage with encoded values and shifts makes misuse easy; register semantics are split across many unrelated blocks in one header; consumers must distinguish logical IRQ enum values from raw register bit masks.
- Study notes: treat it as the canonical ABI between MAX77843 subdrivers and the chip register layout, especially for charger current scaling and MUIC path-switch programming.

## `sources/bpf-next/include/linux/mfd/max8907.h`
- Purpose: public interface and register definitions for the MAX8907 PMIC/MFD, including general PMIC, RTC, charger, ADC/TSC, and regulator identification.
- Important symbols: three I2C addresses (`*_GEN/ADC/RTC_I2C_ADDR`), flat register map macros, regulator IDs `MAX8907_*`, IRQ enum blocks, `struct max8907_platform_data`, and runtime state in `struct max8907`.
- Dependencies/integration: depends on `linux/mutex.h` and `linux/pm.h`; intended for board data and internal MFD/regmap/IRQ setup code coordinating multiple `i2c_client` and `regmap` instances.
- Risks: the IRQ enum reuses `= 0` inside one anonymous enum to define separate domains, so values are not globally unique; safe only if each group is consumed independently.
- Study notes: the struct layout shows the driver model clearly: one parent device with separate regmaps/IRQ chips for charger, on/off, and RTC.

## `sources/bpf-next/include/linux/mfd/max8925.h`
- Purpose: MAX8925 interface header for MFD core, regulators, charger/power blocks, touchscreen, backlight, and platform-data wiring.
- Important symbols: unified subdevice IDs, charger configuration enums (`TOPOFF_THR_*`, `FCHG_*`), register/bit definitions, IRQ numbering, `struct max8925_chip`, and detailed board data structs for backlight/touch/power/regulators.
- Dependencies/integration: includes `linux/mutex.h` and `linux/interrupt.h`; exposes register access helpers (`max8925_reg_read/write`, bulk ops, bit updates) and device lifecycle hooks (`max8925_device_init/exit`).
- Risks: large platform-data surface is board-file era and easy to misconfigure; callback-based charger control (`set_charger`) embeds policy outside the driver.
- Study notes: this header is both public API and low-level register contract; the exported helpers imply many sibling subdrivers talk to the shared parent chip object indirectly via I2C.

## `sources/bpf-next/include/linux/mfd/max8997-private.h`
- Purpose: private/internal register and IRQ definitions for MAX8997/MAX8966 PMIC, MUIC, RTC, haptic, GPIO, charger, and interrupt controller state.
- Important symbols: dense PMIC register enum, MUIC status/control masks, haptic/RTC register enums, grouped IRQ source model (`max8997_irq_source`), logical IRQ enum (`max8997_irq`), and `struct max8997_dev`.
- Dependencies/integration: uses `linux/i2c.h`, `linux/export.h`, and `linux/irqdomain.h`; exposes internal register access helpers and IRQ init/resume entry points for MFD subdrivers.
- Risks: `reg_dump` size is computed by summing end markers from different register spaces, which is compact but non-obvious; multiple slave devices behind one chip raise addressing/context mistakes.
- Study notes: the header reveals the driver architecture well: one parent object owns multiple I2C children plus irq-domain-backed demuxing and cached mask arrays per IRQ group.

## `sources/bpf-next/include/linux/mfd/max8997.h`
- Purpose: public platform/board configuration interface for MAX8997/MAX8966 regulators, MUIC, haptic, charger settings, and LEDs.
- Important symbols: regulator ID enum `max8997_regulators`, `max8997_regulator_data`, MUIC init tuples (`max8997_muic_reg_data`), MUIC/haptic/LED platform-data structs, and the top-level `max8997_platform_data`.
- Dependencies/integration: includes `linux/regulator/consumer.h`; intended for regulator registration plus board/device-tree supplied policy for buck DVS behavior, charger thresholds, MUIC path defaults, and optional haptic/LED subdevices.
- Risks: comments document coupled buck GPIO-DVS behavior; misconfiguration can change voltages of multiple bucks simultaneously unless `ignore_gpiodvs_side_effect` is respected.
- Study notes: most logic here is policy description, not register layout. The most important integration detail is how buck1/2/5 share SET1-3 GPIO DVS lines.

## `sources/bpf-next/include/linux/mfd/max8998-private.h`
- Purpose: private MAX8998/LP3974/LP3979 register map, IRQ numbers, variant IDs, and master-device state for the MFD core.
- Important symbols: register enum for IRQ/status/charger/regulator blocks, IRQ enum and per-bit mask macros, variant enum, `MAX8998_ENRAMP`, and `struct max8998_dev`.
- Dependencies/integration: expects I2C-backed PMIC/RTC children and irq-domain support; exports IRQ init/exit/resume plus register read/write/update helpers for internal consumers.
- Risks: register enum uses implicit consecutive numbering rather than literal hardware offsets, so it only works if backing code maps enum positions directly to real device register indices.
- Study notes: compared with MAX8997, this is a smaller, simpler parent model: one main I2C client, one RTC client, four IRQ registers, cached masks, and variant-specific behavior through `type`.

## `sources/bpf-next/include/linux/mfd/max8998.h`
- Purpose: public platform header for MAX8998 regulator configuration and charger/RTC-related board policy.
- Important symbols: regulator IDs, `struct max8998_regulator_data`, and `struct max8998_platform_data` with buck preset voltages, default DVS indices, wakeup, RTC delay workaround, and charger tuning (`eoc`, `restart`, `timeout`).
- Dependencies/integration: includes `linux/regulator/machine.h`; feeds regulator core registration and MFD policy decisions from platform code.
- Risks: several fields accept only narrow encoded value sets documented in comments; invalid values are easy to pass because types are plain `int`.
- Study notes: `rtc_delay` explicitly documents an LP3974 silicon workaround, useful when tracing why higher-level RTC accesses may sleep or delay.

## `sources/bpf-next/include/linux/mfd/mc13783.h`
- Purpose: MC13783-specific register IDs and IRQ aliases layered on top of the generic `mc13xxx` infrastructure.
- Important symbols: regulator/GPO register indices (`MC13783_REG_*`) and IRQ defines mapping either directly to `MC13XXX_IRQ_*` or to MC13783-only numbers.
- Dependencies/integration: includes `linux/mfd/mc13xxx.h`; mostly a specialization header so subdrivers can use chip-specific names while reusing common MC13xxx core code.
- Risks: mixes true aliases with chip-local numeric IRQs, so consumers must know which interrupts are generic vs MC13783-only.
- Study notes: this header is intentionally thin; nearly all actual API and platform contracts live in `mc13xxx.h`.

## `sources/bpf-next/include/linux/mfd/mc13892.h`
- Purpose: MC13892-specific register/regulator IDs for use with the generic MC13xxx framework.
- Important symbols: flat IDs for switchers, regulators, GPOs, power gates, and coincell.
- Dependencies/integration: only includes `linux/mfd/mc13xxx.h`; this is naming glue for chip-specific subdrivers.
- Risks: very minimal header, so consumers must source all behavioral/API details elsewhere; these are identifiers, not full register descriptions.
- Study notes: unlike `mc13783.h`, there are no IRQ aliases here, suggesting more reuse of generic interrupt numbering or definition elsewhere.

## `sources/bpf-next/include/linux/mfd/mc13xxx.h`
- Purpose: common API and shared platform-data contract for the MC13xxx PMIC family, including register I/O, IRQ management, ADC, regulators, LEDs, buttons, touchscreen, and codec wiring.
- Important symbols: opaque `struct mc13xxx`, lock/read/write/rmw helpers, IRQ request/mask/status API, ADC conversion API, generic IRQ numbers, regulator/LED/buttons/touch/codec platform-data structs, and many LED/ADC bitfield macros.
- Dependencies/integration: includes `linux/interrupt.h`; this is the family-level contract that chip-specific headers and drivers build on.
- Risks: the API is broad and mixes runtime accessors with board data; many macros encode register fields directly and assume caller knows which MC13xxx variant supports them.
- Study notes: this is the core header to read first for MC13783/MC13892 work because it defines the abstractions, shared IRQ namespace, and most exported entry points.

## `sources/bpf-next/include/linux/mfd/mcp.h`
- Purpose: interface for an MCP host/controller abstraction with attachable child drivers.
- Important symbols: `struct mcp`, `struct mcp_ops`, wrapper APIs (`mcp_*`), host lifecycle (`mcp_host_alloc/add/del/free`), `struct mcp_driver`, driver register/unregister, and `mcp_priv`.
- Dependencies/integration: includes `linux/device.h`; models a bus-like framework where controller-specific ops are hidden behind function pointers and child drivers bind through `attached_device`.
- Risks: no visible locking contract beyond a spinlock and use count in `struct mcp`; callers must trust implementation for reference-counting and serialization.
- Study notes: `mcp_priv()` indicates `mcp_host_alloc()` overallocates storage for controller-private state, a common kernel pattern worth remembering when tracing implementations.

## `sources/bpf-next/include/linux/mfd/menelaus.h`
- Purpose: public control API for the Menelaus power-management chip, focused on MMC slot/power and regulator controls.
- Important symbols: `struct menelaus_platform_data` with `late_init`, MMC callback registration, slot/open-drain helpers, voltage-setting functions, slot-pin query, and sleep-enable bit masks like `EN_VPLL_SLEEP`.
- Dependencies/integration: minimal forward declarations only; this is an exported functional API, not a register map header.
- Risks: interface is old-style global function API with no explicit device handle, which implies singleton/global state and limits composability.
- Study notes: the header exposes operations at policy level, not raw register level; useful when identifying legacy board code dependencies.

## `sources/bpf-next/include/linux/mfd/motorola-cpcap.h`
- Purpose: register map and small helper API for the Motorola CPCAP PMIC/MFD, including revision/vendor decoding and interrupt sensing.
- Important symbols: vendor/revision macros, exhaustive register offsets across interrupt, clock, regulator, audio, charger, ADC, USB, GPIO, LED, one-wire, and test blocks; inline helpers `cpcap_get_revision()` and `cpcap_get_vendor()`.
- Dependencies/integration: uses `linux/device.h` and `linux/regmap.h`; helpers rely on `regmap_read()` and `dev_err()`, so child drivers can query silicon identity from the parent regmap.
- Risks: no include guard is visible in this snippet, so multiple inclusion safety depends on outer build context or omitted lines; register namespace is very large and easy to misuse without block context.
- Study notes: helper functions show the key integration style: child drivers should not decode raw version bits themselves. The header is especially useful as a stable register-offset source for regmap-based subdrivers.

## `sources/bpf-next/include/linux/mfd/mp2629.h`
- Purpose: tiny shared header for the MP2629 device, exposing common state and ADC channel enumeration.
- Important symbols: `struct mp2629_data` (`device` + `regmap`) and `enum mp2629_adc_chan` for battery/system/input voltage and current channels.
- Dependencies/integration: includes `linux/device.h` and `linux/regmap.h`; intended for sibling subdrivers to share the parent device context and agree on ADC channel IDs.
- Risks: very small contract, so channel semantics and scaling must be defined elsewhere; enum order likely matters to any channel tables.
- Study notes: this is a coordination header, not a register map. It signals a simple regmap-based design with ADC exposed as named logical channels.

## `sources/bpf-next/include/linux/mfd/mt6323/core.h`
- Purpose: MT6323 core interrupt numbering for PMIC-wide IRQ status bits.
- Important symbols: `enum MT6323_IRQ_STATUS_numbers` with sparse numbering, especially the jump to `LDO = 16`.
- Dependencies/integration: no includes; meant to feed IRQ-domain or regmap-IRQ tables in MT6323 core drivers.
- Risks: sparse enum values mean code must not assume dense 0..N packing for register indexing without handling gaps.
- Study notes: the names expose the high-level interrupt classes: speaker, battery, watchdog, keys, thermal, charger/USB detect, RTC, and overcurrent rails.

## `sources/bpf-next/include/linux/mfd/mt6323/registers.h`
- Purpose: exhaustive hardware register address map for the MediaTek MT6323 PMIC.
- Important symbols: thousands of literal register offsets grouped by subsystem: charger, startup, speaker, top clock/reset, interrupt control/status, SPI/dew security, bucks/LDOs, efuse, RTC mix, audio, AUXADC, and accessory detect.
- Dependencies/integration: no includes; intended as the canonical source for regmap field definitions and subsystem drivers.
- Risks: raw defines only, no grouping types or comments beyond section names; consumers must avoid copy/paste mistakes across very similar register families.
- Study notes: naming is systematic. `_SET`/`_CLR` companion registers imply write-1-to-set/clear programming patterns, which is important when reading core driver code.

## `sources/bpf-next/include/linux/mfd/mt6328/core.h`
- Purpose: MT6328 PMIC interrupt status numbering across three status banks.
- Important symbols: `enum mt6328_irq_status_numbers` with bank-aligned jumps at 16 and 32 for overcurrent, charger/OV, FG, and speaker-related events.
- Dependencies/integration: standalone header for IRQ mapping logic.
- Risks: footer comment says `__MFD_MT6323_CORE_H__` instead of MT6328, indicating a copy/paste mistake in the comment; harmless to compilation but a maintenance smell.
- Study notes: naming suggests this PMIC integrates key events, charger state, fuel-gauge thresholds, and several rail overcurrent sources in one IRQ space.

## `sources/bpf-next/include/linux/mfd/mt6328/registers.h`
- Purpose: full MT6328 PMIC register address catalog.
- Important symbols: extensive offsets for startup/top control, clocks, reset, IRQ control/status/type, bucks (`VPROC`, `VSRAM`, `VLTE`, `VCORE1`, `VSYS22`, `VPA`), ZCD/isink, many LDOs, OTP, RTC/FGADC, audio, AUXADC buffers/thresholds, accessory detect, and charger.
- Dependencies/integration: raw-address source for regmap consumers and subsystem-specific drivers.
- Risks: file is huge and address-heavy; manual auditing is error-prone. Similar naming across analog/digital/LDO groups requires careful subsystem scoping.
- Study notes: like MT6323, the `_SET`/`_CLR` pairs and banked interrupt registers are likely central to the MFD core implementation.

## `sources/bpf-next/include/linux/mfd/mt6331/core.h`
- Purpose: MT6331 PMIC interrupt numbering plus derived constants describing how IRQs are split across control registers.
- Important symbols: `enum mt6331_irq_status_numbers`, `MT6331_IRQ_CON0_BASE/BITS`, and `MT6331_IRQ_CON1_BASE/BITS`.
- Dependencies/integration: likely used by regmap-IRQ setup or a custom IRQ demuxer.
- Risks: `MT6331_IRQ_CON1_BITS` references `MT6331_IRQ_STATUS_VDFS11_OC`, but the enum defines `MT6331_IRQ_STATUS_VDVFS11_OC`; this visible typo would break compilation or produce an unresolved macro.
- Study notes: the base/bits macros show the intended two-bank layout even though the second-bank macro currently appears malformed.

## `sources/bpf-next/include/linux/mfd/mt6331/registers.h`
- Purpose: complete register map for the MT6331 PMIC.
- Important symbols: startup/top/clock/reset/interrupt/dew registers, large buck families (`VDVFS11-14`, `VGPU`, `VCORE1/2`, `VIO18`), isink/analdo/sysldo/digldo, OTP, RTC mix, audio codec/PLL/bias blocks, AUXADC, and accessory detect.
- Dependencies/integration: used as the raw offset layer beneath regmap-driven subsystem drivers.
- Risks: addresses are dense and mostly comment-free beyond block names; correctness depends on downstream code using the right block/register family.
- Study notes: compared with MT6328, this chip exposes more DVFS-specific buck blocks and a richer audio analog register area.

## `sources/bpf-next/include/linux/mfd/mt6332/core.h`
- Purpose: MT6332 interrupt numbering and bank metadata for a four-control-register IRQ layout.
- Important symbols: `enum mt6332_irq_status_numbers` with bank jumps at 16, 32, 45, and 48; companion `MT6332_IRQ_CON{0..3}_BASE/BITS` macros define each bank span.
- Dependencies/integration: designed for IRQ core code to map hardware status/mask registers into a linear IRQ domain.
- Risks: sparse numbering inside banks means code must use the provided base/bit macros rather than assuming perfectly contiguous 16-bit windows.
- Study notes: the interrupt space mixes charger/flash faults, thermal/battery/FG events, speaker, BIF, and regulator overcurrent, showing the PMIC’s broad functional scope.

## `sources/bpf-next/include/linux/mfd/mt6332/registers.h`
- Purpose: exhaustive MT6332 register map for charger, boost, flash, core control, interrupts, BIF, power rails, AUXADC, startup, FGADC, OTP, LDO, IWLED, speaker, and debug blocks.
- Important symbols: top-level IDs/status/interrupt/dew registers around `0x8000+`, then banked regulator blocks around `0x8400+`, AUXADC around `0x8800+`, and startup/FGADC/OTP/LDO blocks around `0x8c00+`.
- Dependencies/integration: pure offset header for regmap-backed MFD children and core driver code.
- Risks: address space is nontrivial and segmented; downstream code must respect subsystem base regions and not confuse similarly named `CON` registers across domains.
- Study notes: BIF and IWLED blocks stand out as chip-specific functional areas worth locating in corresponding drivers when tracing battery ID or backlight support.

## `sources/bpf-next/include/linux/mfd/mt6357/core.h`
- Purpose: MT6357 PMIC IRQ topology description, including top-level interrupt groups, flat IRQ numbering, group base/size macros, and a helper macro to generate group descriptors.
- Important symbols: `enum mt6357_irq_top_status_shift`, `enum mt6357_irq_numbers`, per-group base/bit macros, and `MT6357_TOP_GEN(sp)`.
- Dependencies/integration: `MT6357_TOP_GEN` clearly targets a struct initializer in core IRQ code, using `MTK_PMIC_REG_WIDTH` and per-group `*_TOP_INT_CON0` / `*_TOP_INT_STATUS0` symbols defined elsewhere.
- Risks: heavy token-pasting macro use makes errors hard to diagnose if a group symbol is renamed or missing; the header depends on external register defines not shown here.
- Study notes: this is more abstract than earlier MediaTek core headers. It encodes the IRQ controller layout, not raw register addresses, and is likely consumed by a generic MediaTek PMIC IRQ framework.
