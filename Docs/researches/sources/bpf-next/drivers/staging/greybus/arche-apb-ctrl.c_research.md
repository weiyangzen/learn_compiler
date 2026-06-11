# Research: sources/bpf-next/drivers/staging/greybus/arche-apb-ctrl.c

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/greybus/arche-apb-ctrl.c`
- Purpose: child platform driver that controls AP Bridge power/reset/boot mode and exposes a sysfs `state`.
- Important symbols: `struct arche_apb_ctrl_drvdata`, `coldboot_seq()`, `fw_flashing_seq()`, `standby_boot_seq()`, `poweroff_seq()`, `apb_ctrl_*()` exports, `DEVICE_ATTR_RW(state)`.
- Dependencies/integration: used by the parent Arche platform driver via exported `apb_ctrl_coldboot()`, `apb_ctrl_fw_flashing()`, etc. Depends on GPIOs, optional regulators, pinctrl, DT/property booleans such as `gb,spi-en-active-high` and `arche,init-disable`.
- Risks: `fw_flashing_seq()` calls `regulator_enable(apb->vcore/vio)` without guarding `IS_ERR()`, unlike `coldboot_seq()`, so optional regulator error-pointers look dangerous. Sequence functions do not appear serialized by a lock, despite mutable `state` and GPIO/regulator transitions. Regulator-enable failure paths do not unwind earlier enables.
- Study notes: SPI bus sharing for firmware flashing is modeled by dynamically acquiring/releasing `spi-en`; cold boot always ends by deasserting reset and marking state `ACTIVE`.
