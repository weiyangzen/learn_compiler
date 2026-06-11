# Research: sources/bpf-next/drivers/accel/amdxdna/amdxdna_sysfs.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_sysfs.c`
- Purpose: exports small sysfs surface for device type, VBNV string, and firmware version.
- Key symbols/config: attributes `device_type`, `vbnv`, `fw_version`; `amdxdna_sysfs_init()/fini()`.
- Dependencies/integration: probe calls init after hardware bring-up; remove/probe-failure call fini.
- Risks/study notes: values are read directly from `dev_info` and cached firmware version fields, so visibility depends on successful firmware query during init.
