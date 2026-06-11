# Research: sources/bpf-next/include/linux/mfd/palmas.h

Source group: `group-003779-47a9ac0cff72`
Grouped report: `Docs/researches/groups/group-003779-47a9ac0cff72_research.md`

## `sources/bpf-next/include/linux/mfd/palmas.h`
- Purpose: core shared header for TI Palmas-family PMICs, covering original Palmas parts and TPS65917/TPS659038 relatives; it exposes the MFD parent state, child-device hooks, and the register/bitfield ABI for RTC, SMPS/LDO regulators, resources, GPIO, USB/OTG, GPADC, LEDs, interrupts, and pad muxing.
- Important symbols/configuration: `struct palmas`, `struct palmas_pmic_driver_data`, the platform-data structs (`palmas_pmic_platform_data`, `palmas_resource_platform_data`, etc.), chip ID helpers (`is_palmas()`, `is_palmas_charger()`), feature flags (`PALMAS_PMIC_FEATURE_SMPS10_BOOST`), massive register maps, IRQ enums for Palmas and TPS65917, and inline `palmas_{read,write,bulk_read,bulk_write,update_bits}()` helpers built on `PALMAS_BASE_TO_SLAVE()` / `PALMAS_BASE_TO_REG()`.
- Dependencies/integration: depends on `regmap`, `regulator`, `extcon`, OTG/USB PHY companion, LEDs, and device-tree regulator matching; child drivers are expected to share this header for register definitions and to access the parent’s per-slave regmaps and regmap-irq wiring.
- Risks/study notes: this is a dense, monolithic hardware ABI with variant-specific duplication and many raw bitfields; mistakes around base-address-to-slave translation, choosing Palmas vs TPS65917 register sets, or array indexing by regulator enums can silently hit the wrong register. Study the base/slave addressing scheme first, then the parent/child struct relationships, then the per-block register groups actually used by the target child driver.
