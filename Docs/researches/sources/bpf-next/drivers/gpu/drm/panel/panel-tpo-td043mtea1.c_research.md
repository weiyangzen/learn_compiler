# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-tpo-td043mtea1.c

Source group: `group-001766-ee554137a3d6`
Grouped report: `Docs/researches/groups/group-001766-ee554137a3d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-tpo-td043mtea1.c`
- Purpose: SPI DRM panel driver for the TPO TD043MTEA1 with runtime-configurable mirror/mode/gamma via sysfs.
- Important symbols/configuration: `struct td043mtea1_panel` stores current mode bits, 12-entry gamma table, mirror state, and suspend bookkeeping. Register helpers encode 16-bit SPI words with address/data fields.
- Core behavior: `td043mtea1_power_on()` enables the regulator, delays, drops reset, then programs mode, power, mirror, and gamma. `td043mtea1_power_off()` enters standby in two stages and toggles reset. DRM `prepare/unprepare` mostly proxy to those helpers.
- Dependencies/integration: SPI mode 0 with 16-bit words, single `vcc` regulator, reset GPIO, sysfs attribute group (`vmirror`, `mode`, `gamma`), and custom PM suspend/resume that avoids SPI access while the controller is suspended.
- Sysfs role: lets userspace rewrite panel gamma and flipping live by updating registers directly.
- Risks/study notes: PM logic deliberately preserves a logical “powered_on” intent across SPI suspend and reprograms on resume; sysfs writes are largely unchecked beyond simple parsing/range assumptions; there is no locking around live attribute updates.
