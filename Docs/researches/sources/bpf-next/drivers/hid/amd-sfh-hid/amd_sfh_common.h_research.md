# Research: sources/bpf-next/drivers/hid/amd-sfh-hid/amd_sfh_common.h

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/amd-sfh-hid/amd_sfh_common.h`
Common definitions for AMD MP2/SFH transport: PCI IDs, message register macros, sensor state constants, `AMD_SFH_IDLE_LOOP`, and core structs `amd_mp2_dev`, `amd_mp2_ops`, `amd_mp2_sensor_info`, `sfh_dev_status`. Integration role is to provide the ABI between PCIe transport, descriptor generators, client layer, and SFH 1.1 extensions. Important details: `amd_mp2_ops` is the central vtable, and `amd_get_c2p_val()/amd_get_p2c_val()` abstract register layout differences by `rver`. Risk/study point: almost all runtime behavior is late-bound through `amd_mp2_ops`, so tracing actual control flow requires knowing which ops table was installed.
