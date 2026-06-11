## `sources/bpf-next/include/linux/mfd/palmas.h`
- Purpose: core shared header for TI Palmas-family PMICs, covering original Palmas parts and TPS65917/TPS659038 relatives; it exposes the MFD parent state, child-device hooks, and the register/bitfield ABI for RTC, SMPS/LDO regulators, resources, GPIO, USB/OTG, GPADC, LEDs, interrupts, and pad muxing.
- Important symbols/configuration: `struct palmas`, `struct palmas_pmic_driver_data`, the platform-data structs (`palmas_pmic_platform_data`, `palmas_resource_platform_data`, etc.), chip ID helpers (`is_palmas()`, `is_palmas_charger()`), feature flags (`PALMAS_PMIC_FEATURE_SMPS10_BOOST`), massive register maps, IRQ enums for Palmas and TPS65917, and inline `palmas_{read,write,bulk_read,bulk_write,update_bits}()` helpers built on `PALMAS_BASE_TO_SLAVE()` / `PALMAS_BASE_TO_REG()`.
- Dependencies/integration: depends on `regmap`, `regulator`, `extcon`, OTG/USB PHY companion, LEDs, and device-tree regulator matching; child drivers are expected to share this header for register definitions and to access the parent’s per-slave regmaps and regmap-irq wiring.
- Risks/study notes: this is a dense, monolithic hardware ABI with variant-specific duplication and many raw bitfields; mistakes around base-address-to-slave translation, choosing Palmas vs TPS65917 register sets, or array indexing by regulator enums can silently hit the wrong register. Study the base/slave addressing scheme first, then the parent/child struct relationships, then the per-block register groups actually used by the target child driver.

## `sources/bpf-next/include/linux/mfd/pf1550.h`
- Purpose: shared declarations for the NXP/Freescale PF1550 PMIC, spanning PMIC, charger, OTP access, and interrupt domains.
- Important symbols/configuration: `enum pf1550_pmic_reg` flattens PMIC, charger, test, and end-of-map addresses; OTP keys (`PF1550_OTP_*_KEY`), charger state constants (`PF1550_CHG_*`), top-level IRQ masks (`IRQ_REGULATOR`, `IRQ_ONKEY`, `IRQ_CHG`), per-domain IRQ enums, regulator IDs, and `struct pf1550_ddata` with regmap plus four `regmap_irq_chip_data *` handles and DVS enable flags.
- Dependencies/integration: depends on `i2c` and `regmap`; this header is the handoff surface between the PF1550 MFD core and regulator/charger/onkey child drivers, especially for interrupt fanout and OTP/DVS capability handling.
- Risks/study notes: multiple interrupt subdomains reuse the same bit values in different status bytes, so callers must always pair mask constants with the correct register bank. The register enum also mixes unrelated functional regions, so review the exact address block a child driver touches before assuming contiguity.

## `sources/bpf-next/include/linux/mfd/qcom_rpm.h`
- Purpose: minimal public API for Qualcomm RPM writes from client drivers.
- Important symbols/configuration: opaque `struct qcom_rpm`, state selectors `QCOM_RPM_ACTIVE_STATE` and `QCOM_RPM_SLEEP_STATE`, and `qcom_rpm_write()` taking `state`, `resource`, a `u32` payload buffer, and element count.
- Dependencies/integration: only depends on basic types; downstream power/clock/regulator consumers use this header to issue RPM requests without depending on implementation details.
- Risks/study notes: the resource IDs and buffer format are completely opaque here, so this header alone is not enough to build correct requests. Study the specific caller or RPM resource definitions that populate `resource` and `buf`.

## `sources/bpf-next/include/linux/mfd/qnap-mcu.h`
- Purpose: shared interface for the QNAP MCU MFD driver and its children.
- Important symbols/configuration: `struct qnap_mcu_variant` describes board-specific serial characteristics and capabilities (`baud_rate`, drive count, PWM bounds, `usb_led` presence); `qnap_mcu_exec()` and `qnap_mcu_exec_with_ack()` expose the raw request/reply command channel.
- Dependencies/integration: only uses basic types; child drivers are expected to receive a `struct qnap_mcu *` from the core and speak the device protocol through the exec helpers.
- Risks/study notes: protocol framing is intentionally abstracted away, but this header provides no command IDs or reply layouts, so correctness depends entirely on caller-side protocol knowledge. Study command byte sequences in users of `qnap_mcu_exec*()`.

## `sources/bpf-next/include/linux/mfd/rave-sp.h`
- Purpose: core definitions for the RAVE SP system processor MFD driver, including command IDs and event-notifier plumbing.
- Important symbols/configuration: `enum rave_sp_command` lists firmware/status/reset/I2C-status/control-events commands and the event base; `rave_sp_action_pack()` and unpack helpers encode an 8-bit event and 8-bit value into an `unsigned long`; `rave_sp_exec()` is the raw command path and `devm_rave_sp_register_event_notifier()` exposes event subscription.
- Dependencies/integration: depends on the notifier API; child drivers talk to the SP through the exec function and react to async events via notifier blocks.
- Risks/study notes: the header defines opcodes but not payload schemas, so wire-format interpretation lives elsewhere. The action packing assumes event/value remain 8-bit quantities; that is compact but easy to misuse if a caller passes wider data.

## `sources/bpf-next/include/linux/mfd/rc5t583.h`
- Purpose: shared core interface for the Ricoh RC5T583 PMIC, covering register maps, interrupt topology, GPIOs, regulators, and sleep/external power-request controls.
- Important symbols/configuration: large register-offset set for IRQ, sleep sequencing, regulators, GPIO, and RTC; enums for PMIC IRQs, GPIO IDs, deepsleep IDs, external control pins, and regulators; `struct rc5t583` stores regmap plus IRQ shadow state; `struct rc5t583_platform_data` carries board configuration for GPIO base, shutdown behavior, deepsleep slots, external power control, and regulator init data; inline regmap helpers wrap reads and bit updates.
- Dependencies/integration: depends on `regmap`, `mutex`, and core kernel types; the MFD parent uses this header to expose IRQ initialization (`rc5t583_irq_init/exit`) and external power-request configuration to child drivers.
- Risks/study notes: this is an older platform-data-heavy interface, so board configuration is easy to get wrong if sleep slots or external power-request mappings do not match hardware wiring. The grouped IRQ shadow arrays (`group_irq_en`, `irq_en_reg`, `gpedge_reg`) are sized by macros and must stay aligned with the register-bank layout.

## `sources/bpf-next/include/linux/mfd/rdc321x.h`
- Purpose: small header for RDC321x southbridge MFD children, mainly GPIO and watchdog.
- Important symbols/configuration: PCI config-space offsets (`RDC321X_WDT_CTRL`, `RDC321X_GPIO_*`) and two pdata structs carrying the southbridge `pci_dev *`; GPIO pdata also carries `max_gpios`, with a global `RDC321X_NUM_GPIO` of 59.
- Dependencies/integration: depends on PCI and basic types; the MFD parent hands the southbridge PCI device down to child watchdog/GPIO drivers through these pdata structs.
- Risks/study notes: this interface is tightly coupled to PCI config-register access and assumes fixed southbridge register layout. Confirm which child uses `RDC321X_NUM_GPIO` versus the runtime `max_gpios` field before assuming all 59 lines are valid.

## `sources/bpf-next/include/linux/mfd/retu.h`
- Purpose: very small interface for Retu/Tahvo MFD access.
- Important symbols/configuration: opaque `struct retu_dev`, raw `retu_read()` / `retu_write()` accessors, a few register numbers (`RETU_REG_WATCHDOG`, `RETU_REG_CC1`, `RETU_REG_STATUS`), and a single Tahvo VBUS interrupt/status bit definition.
- Dependencies/integration: no local includes beyond what callers may already have in scope; child drivers are expected to treat Retu access as an abstract read/write service.
- Risks/study notes: this header is intentionally sparse and does not include `linux/types.h` despite using `u8`/`u16`, so include ordering matters. It also exposes almost no protocol structure, so meaningful work requires inspecting the actual Retu/Tahvo consumers.

## `sources/bpf-next/include/linux/mfd/rk808.h`
- Purpose: monolithic shared register/IRQ/header for many Rockchip PMIC families: RK801, RK805, RK806, RK808, RK816, RK817/RK809, and RK818.
- Important symbols/configuration: per-family regulator ID enums, massive per-family register maps, IRQ enumerations and masks, battery/charger/RTC/codec/GPIO definitions, PMIC IDs (`RK80x_ID` values), and `struct rk808` holding `regmap`, variant ID, and the selected regmap/IRQ-chip descriptors; exported lifecycle hooks are `rk8xx_probe()`, `rk8xx_suspend()`, `rk8xx_resume()`, and `rk8xx_shutdown()`.
- Dependencies/integration: depends on regulator machine data and `regmap`; this header is the central ABI used by the Rockchip MFD core and numerous child drivers spanning regulators, RTC, charger, battery gauge, GPIO, and codec.
- Risks/study notes: the file mixes multiple chip families with overlapping names and similar-but-not-identical register layouts, so variant selection is the main correctness hazard. Study it by family, not linearly; identify the target chip first, then only use that family’s register/IRQ subset.

## `sources/bpf-next/include/linux/mfd/rn5t618.h`
- Purpose: shared core definitions for the Ricoh RN5T618-family PMICs, including RN5T567 and RC5T619 variants.
- Important symbols/configuration: flat register map across power control, regulators, ADC, GPIO, RTC, charger, and fuel-gauge/coulomb-counter blocks; variant enum (`RN5T567`, `RN5T618`, `RC5T619`), regulator IDs, grouped IRQ domain IDs (`RN5T618_IRQ_*`), selected bit masks for watchdog/power-off history, and `struct rn5t618` containing `regmap`, `variant`, IRQ, and `regmap_irq_chip_data`.
- Dependencies/integration: depends on `regmap`; child drivers share this header with the MFD core to access raw registers and to branch on the PMIC variant.
- Risks/study notes: almost everything is exposed as raw addresses and small masks, with little type structure around sub-blocks. Because several related chips share one header, confirm that a referenced register exists and behaves the same on the selected `variant` before reusing code across RN5T567/RN5T618/RC5T619.

## `sources/bpf-next/include/linux/mfd/rohm-bd71815.h`
- Purpose: shared definitions for the ROHM BD71815 PMIC, spanning regulators, RTC, charger, battery monitor, coulomb counter, GPIO/GPO, and interrupt status.
- Important symbols/configuration: regulator IDs, a large register enum with functional gaps, numerous per-register masks for buck/LDO enable and mode control, RTC and battery/charger status bits, interrupt enable masks and detailed interrupt enums, and coulomb-counter helpers like `CCNTRST`, `CCNTENB`, and direction bits.
- Dependencies/integration: depends on `regmap`; this header is the common ABI for ROHM BD71815 MFD children such as regulator, RTC, charger, battery-monitor, and power-key logic.
- Risks/study notes: the register enum mixes domains densely, and there are visible duplicate macro names (`VBAT_MON_DET` / `VBAT_MON_RES`) plus placeholder entries like `BD71815_REG_IGNORE_0`, so readers should prefer the specific functional block they need rather than assuming the enum is a clean linear map. Pay attention to whether a mask refers to an enable register, a latched status register, or a measurement register.

## `sources/bpf-next/include/linux/mfd/rohm-bd71828.h`
- Purpose: shared register and interrupt definitions for the ROHM BD71828 PMIC.
- Important symbols/configuration: regulator IDs and voltage-table sizes, run/idle/suspend/LPSR enable masks, DVS control-selection masks for BUCK1/2/6/7, per-regulator control register addresses, GPIO/32k/RTC/charger/battery/LED register blocks, grouped main IRQ masks (`BD71828_INT_*_MASK`) plus detailed per-source IRQ enums and bit masks.
- Dependencies/integration: depends on `bits.h` and ROHM shared/generic MFD headers; child drivers use this header together with the shared ROHM infrastructure to implement regulators, RTC, LEDs, charger, fuel-gauge, and GPIO features.
- Risks/study notes: like other PMIC MFD headers, this is a dense raw-register ABI; correct use depends on pairing the right interrupt group register with the right bit definitions and respecting which rails support DVS vs fixed-voltage behavior. Study main IRQ grouping first, then the regulator mode/DVS controls, then the battery/charger measurement registers.
