# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_gmin_platform.c

Source group: `group-003321-51352c6fb9de`
Grouped report: `Docs/researches/groups/group-003321-51352c6fb9de_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_gmin_platform.c`
- Purpose: legacy platform-data/ACPI/EFI glue for sensor registration, power rails, GPIOs, clocks, and CSI metadata on Bay Trail/Cherry Trail systems.
- Important symbols/configuration: global `gmin_subdevs[]` and `pdata_subdevs[]`; `gmin_get_var_int()` resolves config from DMI quirks, sensor `_DSM`, or EFI variables; PMIC-specific control paths (`PMIC_AXP`, `PMIC_TI`, `PMIC_CRYSTALCOVE`) implement rail toggling; `gmin_camera_platform_data()` returns callback tables used by sensor drivers; `atomisp_register_sensor_no_gmin()` is the fallback direct-registration path.
- Dependencies: ACPI, EFI runtime services, clocks, GPIO/regulator APIs, Intel PMIC opregion access, V4L2 subdev hostdata, and atomisp public platform headers.
- Integration role: this is older discovery/power plumbing parallel to the newer CSI2 bridge path. It creates platform callbacks sensors use for power sequencing and CSI descriptor setup, and it populates the subdevice table consumed by the ISP.
- Risks: lots of board-specific hardcoded quirks and PMIC register pokes; global shared enable counters for rails imply cross-sensor coupling; ACPI/EFI fallback ordering is complex; intentional comments note incomplete ACPI power-resource coverage.
- Study notes: separate the concerns: config discovery (`gmin_get_*`), PMIC/clock control (`gmin_v*`, `gmin_flisclk_ctrl`), and sensor registration (`atomisp_register_i2c_module`, `gmin_camera_platform_data`).
