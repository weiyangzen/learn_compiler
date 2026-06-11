# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_fw.c

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_fw.c`
- Purpose/integration: Implements GSC firmware state queries, binary-version extraction, upload to dedicated stolen memory, hardware submission of the `GSC_FW_LOAD` command, wait-for-init, and compatibility-version query through HECI.
- Key symbols/deps/risks: `intel_gsc_fw_get_binary_info()` walks layout pointers -> BPDT -> CPD -> `RBEP.man` manifest; `intel_gsc_uc_fw_upload()` coordinates copy, FLR-on-fini setup, load submission, init wait, compatibility query, and firmware-status transitions. Visible risks include strict binary-layout assumptions, use of `strcmp()` on fixed-width CPD entry names, no obvious explicit error if the manifest entry is missing, and hard-coded ARL minimum-version gates.
