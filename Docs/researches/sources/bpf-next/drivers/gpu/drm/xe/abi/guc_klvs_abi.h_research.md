# Research: sources/bpf-next/drivers/gpu/drm/xe/abi/guc_klvs_abi.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_klvs_abi.h`
Defines generic KLV wire format plus the keyspace for global config, self-config, opt-in features, scheduling policy, VGT policy, VF configuration, and workaround KLVs. Important symbols are `GUC_KLV_0_KEY/LEN`, many `*_KEY`/`*_LEN` pairs, scheduler-group bounds from `guc_scheduler_abi.h`, and value limits like `GUC_KLV_VF_CFG_EXEC_QUANTUM_MAX_VALUE`; it depends on `<linux/types.h>` and `abi/guc_scheduler_abi.h`. Integration role is the payload schema for several `HOST2GUC`/SR-IOV config actions; study notes: payload lengths vary between scalar, 64-bit, zero-length, and variable-length arrays, and some comments describe version/platform gating not encoded in macros.
