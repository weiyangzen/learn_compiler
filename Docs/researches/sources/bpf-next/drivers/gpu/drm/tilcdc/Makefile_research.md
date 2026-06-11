# Research: sources/bpf-next/drivers/gpu/drm/tilcdc/Makefile

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tilcdc/Makefile`
- Purpose: object composition for the tilcdc driver.
- Important symbols/config: `ccflags-y += -Werror` unless `KCFLAGS` already contains `-W`; `tilcdc-y` builds the core from plane/crtc/encoder/driver objects; legacy panel support adds both C and generated `.dtbo.o`.
- Dependencies/integration: Kconfig options control whether the legacy overlay object is linked.
- Risks/study notes: the local `-Werror` makes this directory sensitive to compiler warning changes.
