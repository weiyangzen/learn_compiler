# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/Kbuild

Source group: `group-001737-3f28b60cd4b2`
Grouped report: `Docs/researches/groups/group-001737-3f28b60cd4b2_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/Kbuild`
- Purpose: build manifest for device-level engine/support sources.
- Important symbols/configuration: compiles `acpi.o`, `base.o`, `ctrl.o`, `pci.o`, `tegra.o`, and `user.o`.
- Dependencies/integration: this fragment assembles the core device bring-up/control plane pieces.
- Risks/study notes: only a subset of those compiled sources is shown here; `pci.o`, `tegra.o`, and `user.o` behaviors are out of scope for this work item.
