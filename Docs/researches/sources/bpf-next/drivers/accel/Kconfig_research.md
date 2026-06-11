# Research: sources/bpf-next/drivers/accel/Kconfig

Source group: `group-000976-3ac0432afebe`
Grouped report: `Docs/researches/groups/group-000976-3ac0432afebe_research.md`

## `sources/bpf-next/drivers/accel/Kconfig`
- Purpose: defines the DRM-based compute acceleration framework menu and sources individual accel driver Kconfigs.
- Important symbols/configuration: `menuconfig DRM_ACCEL`, gated by `if DRM`; help text explains separate accel device nodes (`/dev/accel*`) despite DRM integration.
- Dependencies/integration: only visible when `DRM` is enabled; sources vendor/device menus including `amdxdna`, `ethosu`, `habanalabs`, `ivpu`, `qaic`, `rocket`.
- Risks: none in code terms, but this is the policy switch that exposes the whole accel framework; any dependency mistake here can make downstream drivers selectable when their subsystem assumptions are false.
- Study notes: the help text clarifies the design split: shared DRM infrastructure, separate user-space major/device namespace from GPUs.
