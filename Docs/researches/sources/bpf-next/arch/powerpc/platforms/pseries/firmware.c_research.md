# Research: sources/bpf-next/arch/powerpc/platforms/pseries/firmware.c

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/firmware.c`
- Purpose: early firmware feature detection for pSeries from flat DT properties before the device tree is unflattened.
- Important symbols/config: `hypertas_fw_features_table[]` maps `ibm,hypertas-functions` strings to `FW_FEATURE_*` bits, including wildcard suffix handling; `vec5_fw_features_table[]` maps architecture vector 5 bits to firmware feature bits.
- Dependencies/integration: `pseries_probe_fw_features()` runs `of_scan_flat_dt()`, setting global `powerpc_firmware_features` used widely across the platform. Secure-guest mode disables `FW_FEATURE_PUT_TCE_IND` even if firmware advertises it.
- Risks/study notes: matching logic is string-table driven and tolerant of missing properties. Only depth-1 flat-DT nodes named `rtas`/`rtas@0` and `chosen` are examined here.
