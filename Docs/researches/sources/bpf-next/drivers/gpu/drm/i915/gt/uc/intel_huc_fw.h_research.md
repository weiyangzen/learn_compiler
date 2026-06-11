# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_huc_fw.h

Source group: `group-001684-5651ab69e2b9`
Grouped report: `Docs/researches/groups/group-001684-5651ab69e2b9_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_huc_fw.h`
- Purpose: declarations for HuC firmware upload/auth/parse helpers.
- Important exports: `intel_huc_fw_load_and_auth_via_gsc`, `intel_huc_fw_auth_via_gsccs`, `intel_huc_fw_upload`, and `intel_huc_fw_get_binary_info`.
- Integration role: separates transport/binary parsing from higher-level HuC lifecycle in `intel_huc.c`.
- Study note: the API surface makes the split between “load/auth transport” and “runtime HuC state” explicit.
