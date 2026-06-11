# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_survivability_mode.c

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_survivability_mode.c`
- Purpose: Implements boot/runtime survivability mode, a reduced-function recovery path for failed firmware boot/runtime states with sysfs telemetry exposure.
- Important symbols/config: `xe_survivability_mode_is_requested()`, `xe_survivability_mode_boot_enable()`, `xe_survivability_mode_runtime_enable()`, breadcrumb parsing via `populate_survivability_info()`, sysfs files `survivability_mode` and `survivability_info/*`, and FDO-mode handling for direct SPI/NVM recovery.
- Dependencies/integration/risk/study: Integrates with configfs, PCODE scratch registers/MMIO, HECI GSC, VSEC, NVM, I2C, wedge APIs, and Battlemage+ dGFX gating. Risks: runtime mode can proceed even if detailed info group creation is skipped; boot mode on breadcrumb version `<2` rejects critical failures with `-ENXIO`; userspace must clear manual survivability mode after flashing.
