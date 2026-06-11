# Research: sources/bpf-next/drivers/soc/hisilicon/kunpeng_hccs.h

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/hisilicon/kunpeng_hccs.h`
- Purpose: protocol/data-model header for the Kunpeng HCCS driver.
- Important symbols/config: topology structs `hccs_dev/chip_info/die_info/port_info`; PCC request/response descriptors (`hccs_req_desc`, `hccs_rsp_desc`, `hccs_desc`); firmware subcommands and lane-PM operation constants.
- Dependencies/integration: shared only with `kunpeng_hccs.c` in this subset, but it defines the ABI contract with firmware and the sysfs-facing topology objects.
- Risks/study notes: many structure sizes are constrained by `HCCS_PCC_SHARE_MEM_BYTES = 64`; comments note that actual payload space depends on PCC header format, which explains the version-specific shared-memory fill/copy logic in the C file.
