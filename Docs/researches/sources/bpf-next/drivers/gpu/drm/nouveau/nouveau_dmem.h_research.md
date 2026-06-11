# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_dmem.h

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_dmem.h`
Public interface for Nouveau DMEM support, compiled only when `CONFIG_DRM_NOUVEAU_SVM` is enabled. It exports lifecycle hooks (`nouveau_dmem_init/fini/suspend/resume`), VRAM migration entrypoint `nouveau_dmem_migrate_vma()`, and `nouveau_dmem_page_addr()` for turning a device-private page into a VRAM address.

Dependencies are minimal: forward declarations plus `nvif/os.h`. Integration role is to let core driver, SVM, and migration code call into DMEM without pulling implementation details into unrelated units.

Study note: the disabled-config branch only stubs lifecycle functions, not `nouveau_dmem_migrate_vma()` or `nouveau_dmem_page_addr()`, implying those callers are expected to be similarly config-gated elsewhere.
