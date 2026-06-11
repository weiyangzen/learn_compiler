# Research: sources/bpf-next/drivers/gpu/drm/msm/Makefile

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/Makefile`
Purpose: build graph for MSM DRM, including core objects, display submodules, Adreno generations, and generated register headers. Important symbols/config: `adreno-y`, `msm-display-*`, `msm-y`, config-gated object sets, header generation rules using `registers/gen_header.py`, and `ADRENO_HEADERS`/`DISPLAY_HEADERS` dependency lists. Dependencies/integration: ties Kconfig flags to concrete object files and ensures XML-derived headers are generated before dependent objects compile. Risks/study notes: build correctness depends on the generated header pipeline; `CONFIG_DRM_MSM_VALIDATE_XML` changes generator behavior and adds schema validation cost/failure modes.
