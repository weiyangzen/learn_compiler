# Research: sources/bpf-next/drivers/gpu/drm/drm_client_sysrq.c

Source group: `group-001627-98ed060ed774`
Grouped report: `Docs/researches/groups/group-001627-98ed060ed774_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_client_sysrq.c`
- Purpose: emergency SysRq-based restoration path for DRM client displays, intended to bring framebuffer console output back.
- Important symbols/configuration: built only under `CONFIG_MAGIC_SYSRQ`; global `drm_client_sysrq_dev_list` guarded by `drm_client_sysrq_dev_lock`; key `'v'` is registered with help text `"force-fb(v)"`.
- Execution model: SysRq handler only schedules `drm_client_sysrq_restore_work`; the work item iterates registered DRM devices and calls `drm_client_dev_restore(dev, true)` unless `dev->switch_power_state == DRM_SWITCH_POWER_OFF`.
- Dependencies/integration role: integrates with the generic SysRq subsystem and the client event restore hook.
- Risks/study notes: restore work intentionally ignores error reporting; registration is global across devices and only installs the SysRq key on the first device, removing it when the last device unregisters.
