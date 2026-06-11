# Research: sources/bpf-next/drivers/scsi/qedi/qedi_sysfs.c

Source group: `group-003256-f5123d751297`
Grouped report: `Docs/researches/groups/group-003256-f5123d751297_research.md`

## `sources/bpf-next/drivers/scsi/qedi/qedi_sysfs.c`
- Purpose: minimal sysfs exposure for per-host link state and link speed.
- Important symbols:
  - `qedi_dev_to_hba()` converts sysfs device to `qedi_ctx`.
  - `port_state_show()` reports `Online` vs `Linkdown` from `qedi->link_state`.
  - `speed_show()` queries live link info through `qedi_ops->common->get_link`.
  - `qedi_shost_groups` is exported and referenced by the SCSI host template.
- Dependencies/integration:
  - Depends on the host-private `qedi_ctx` layout and the QED common ops table.
  - This file is integrated via `.shost_groups = qedi_shost_groups` in `qedi_host_template`.
- Risks:
  - `speed_show()` does not gate on link-up state, so returned speed may be stale or zero depending on lower-layer behavior.
- Study notes:
  - Small file, but important because it is the user-visible sysfs extension point for this driver.
