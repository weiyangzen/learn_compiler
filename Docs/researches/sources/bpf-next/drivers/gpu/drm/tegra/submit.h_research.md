# Research: sources/bpf-next/drivers/gpu/drm/tegra/submit.h

Source group: `group-001811-7d7ea9cedbe5`
Grouped report: `Docs/researches/groups/group-001811-7d7ea9cedbe5_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/submit.h`
- Purpose: small internal header for submit-path metadata and firewall validation prototype.
- Important symbols:
  - `struct tegra_drm_used_mapping`
  - `struct tegra_drm_submit_data`
  - `tegra_drm_fw_validate()`
- Dependencies: relies on `struct tegra_drm_mapping` and `struct tegra_drm_client` declarations from surrounding Tegra DRM code.
- Integration role: links `submit.c` with firewall-aware engines by carrying the set of mapped BOs referenced by a job.
- Risks: thin interface; correctness depends on external validator honoring `used_mappings` semantics.
- Study notes: the header exists to decouple generic submit plumbing from engine-specific command firewall logic.
