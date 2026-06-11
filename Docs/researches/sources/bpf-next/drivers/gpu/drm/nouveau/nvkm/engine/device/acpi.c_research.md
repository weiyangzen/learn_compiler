# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/acpi.c

Source group: `group-001737-3f28b60cd4b2`
Grouped report: `Docs/researches/groups/group-001737-3f28b60cd4b2_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/acpi.c`
- Purpose: optional ACPI notifier integration so NVKM can react to AC adapter power-source events.
- Important symbols: under `CONFIG_ACPI`, `nvkm_acpi_ntfy()` checks `info->device_class == "ac_adapter"` and calls `nvkm_clk_pwrsrc(device)`; `nvkm_acpi_init()/fini()` register and unregister `device->acpi.nb`.
- Dependencies/integration: depends on ACPI notifier APIs and `subdev/clk.h`. Device init/fini in `base.c` call these hooks around full-device lifecycle.
- Risks/study notes: non-ACPI builds compile to no-op wrappers. The notifier only reacts to one device class string.
