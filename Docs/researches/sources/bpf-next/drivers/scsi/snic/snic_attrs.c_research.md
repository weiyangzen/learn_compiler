# Research: sources/bpf-next/drivers/scsi/snic/snic_attrs.c

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/snic/snic_attrs.c`
- Purpose: exposes per-host sysfs attributes for symbolic name, driver state, driver version, and link state.
- Important symbols/deps: `snic_show_*` helpers, `DEVICE_ATTR(...)`, and exported `snic_host_groups`; depends on `class_to_shost()`, `shost_priv()`, `snic_get_state()`, and `svnic_dev_link_status()`.
- Risks/study notes: `snic_show_state()` indexes `snic_state_str` directly instead of using `snic_state_to_str()`, so out-of-range state values would be unsafe; `link_state` refreshes from hardware only for DAS mode, otherwise it reports cached state.
