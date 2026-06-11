# Research: sources/bpf-next/drivers/gpu/drm/xe/abi/guc_capture_abi.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_capture_abi.h`
Describes GuC register-capture and error-state dump layouts shared between host and firmware. Key pieces are list/type/class enums, packed MMIO descriptor structs (`guc_mmio_reg`, `guc_mmio_reg_set`), capture-list headers, and runtime dump formats (`guc_state_capture_t`, `guc_state_capture_group_t`) with `GENMASK`-encoded metadata fields; it depends on `<linux/types.h>` and standard kernel bit macros. Integration role is binary layout definition for ADS registration and log/state-capture parsing; risks are packed/flexible-array ABI stability and the SR-IOV `owner/VFID` interpretation embedded in headers.
