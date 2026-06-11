# Research: sources/bpf-next/arch/powerpc/include/asm/firmware.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/firmware.h`
- Purpose: central firmware feature bit definitions and capability queries for PowerPC platforms.
- Important symbols: many `FW_FEATURE_*` bitmasks, aggregate enums such as `FW_FEATURE_PSERIES_POSSIBLE`, `FW_FEATURE_POSSIBLE`, `FW_FEATURE_ALWAYS`, global `powerpc_firmware_features`, macro `firmware_has_feature()`, NMI-related globals `fwnmi_active`, `ibm_nmi_interlock_token`.
- Dependencies/integration: configuration combines possible/always features for pSeries, PowerNV, PS3, native hash MMU; `pseries_probe_fw_features()` is enabled only for `CONFIG_PPC_PSERIES`. Fixup sections use `__start___fw_ftr_fixup`.
- Risks/study notes: feature checks are split between compile-time “always” and runtime-discovered “possible”; consumers need to understand that `firmware_has_feature()` short-circuits on compile-time guarantees.
