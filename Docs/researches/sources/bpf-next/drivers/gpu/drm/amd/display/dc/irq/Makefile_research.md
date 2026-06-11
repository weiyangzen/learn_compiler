# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/Makefile

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/Makefile`
- Purpose: build manifest for the DC IRQ subcomponent across DCE/DCN generations.
- Important symbols/configuration: base `irq_service.o`, per-generation object lists (`IRQ_DCE60`, `IRQ_DCN1`, `IRQ_DCN42`, etc.), `CONFIG_DRM_AMD_DC_SI` gating for DCE6x, and accumulation into `AMD_DISPLAY_FILES`.
- Dependencies/integration: ties versioned IRQ implementations into the overall AMD display build via `$(AMDDALPATH)/dc/irq/...`.
- Risks/study notes: file is declarative but reveals supported ASIC generations and naming conventions; missing an entry here would silently exclude a generation-specific implementation from the build.
