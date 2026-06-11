# Research: sources/bpf-next/drivers/gpu/drm/hyperv/Makefile

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hyperv/Makefile`
- Purpose: build manifest for Hyper-V DRM.
- Important symbols/config: final module is composed of driver, modeset, and VMBus protocol objects.
- Dependencies: `CONFIG_DRM_HYPERV`.
- Integration role: documents the three-way split between bus/bootstrap, KMS, and protocol transport.
- Risks/study notes: none beyond straightforward object composition.
