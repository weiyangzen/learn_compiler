# Research: sources/bpf-next/drivers/gpu/drm/xe/abi/guc_lic_abi.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_lic_abi.h`
Defines the in-memory Log Init Config structure populated by GuC at log init. Important symbols are `enum guc_lic_type`, `GUC_LIC_MAGIC`, version masks/constants, and `struct guc_lic` with counted flexible-array `data`; it only depends on `<linux/types.h>`. Integration role is providing typed startup metadata inside the log buffer allocation; study notes: consumers must KLV-parse `data[]` and gate on `magic/version` rather than assuming layout.
