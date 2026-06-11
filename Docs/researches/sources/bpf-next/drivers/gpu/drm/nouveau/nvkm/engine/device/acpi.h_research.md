# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/acpi.h

Source group: `group-001737-3f28b60cd4b2`
Grouped report: `Docs/researches/groups/group-001737-3f28b60cd4b2_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/acpi.h`
- Purpose: small header declaring the ACPI init/fini hooks for `struct nvkm_device`.
- Important symbols/configuration: forward declares `struct nvkm_device`; includes `core/os.h`; exports `nvkm_acpi_init()` and `nvkm_acpi_fini()`.
- Dependencies/integration: included by device base code.
- Risks/study notes: no conditional prototypes; the implementation itself handles `CONFIG_ACPI`.
