# Research: sources/bpf-next/drivers/usb/typec/ucsi/Kconfig

Source group: `group-003465-ffb0b8871b85`
Grouped report: `Docs/researches/groups/group-003465-ffb0b8871b85_research.md`

## `sources/bpf-next/drivers/usb/typec/ucsi/Kconfig`
- **Purpose:** Kconfig surface for the UCSI core and its transport/platform drivers.
- **Important symbols/configuration:** `TYPEC_UCSI` core option, plus transport backends `UCSI_ACPI`, `UCSI_CCG`, `UCSI_STM32G0`, `UCSI_PMIC_GLINK`, `CROS_EC_UCSI`, and platform-specific drivers `UCSI_LENOVO_YOGA_C630`, `UCSI_HUAWEI_GAOKUN`.
- **Dependencies:** Core UCSI forbids big-endian builds and is compatible with or without `USB_ROLE_SWITCH`. Individual backends depend on ACPI, I2C, ChromeOS EC, PMIC GLINK, DRM, or platform EC drivers.
- **Integration role:** Controls which pieces from `drivers/usb/typec/ucsi/` are compiled and what subsystem dependencies are pulled in.
- **Risks:** `depends on USB_ROLE_SWITCH || !USB_ROLE_SWITCH` makes the dependency effectively unconditional and mainly serves Kconfig visibility/selection symmetry rather than gating behavior.
- **Study notes:** Use this with the Makefile to understand which optional source files are part of `typec_ucsi.o` versus separate backend modules.
