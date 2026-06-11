# Research: sources/bpf-next/drivers/scsi/fnic/fnic_attrs.c

Source group: `group-003202-2dd4e697b37f`
Grouped report: `Docs/researches/groups/group-003202-2dd4e697b37f_research.md`

## `sources/bpf-next/drivers/scsi/fnic/fnic_attrs.c`
Small sysfs attribute implementation exposing FNIC driver state, version, and link status through the SCSI host device.

- Purpose: provides user-visible read-only attributes under the host device.
- Important symbols: `fnic_show_state()`, `fnic_show_drv_version()`, `fnic_show_link_state()`, `fnic_host_groups`.
- Dependencies: `fnic.h`, SCSI host private data layout (`shost_priv(class_to_shost(dev))`), sysfs helpers.
- Integration role: exports a minimal operational view of the driver without touching discovery logic directly.
- Risks: link status is inferred from `iport.state` being neither `INIT` nor `LINK_WAIT`; this is a coarse interpretation, not a hardware link register read.
- Study notes: useful for seeing how the driver stores its backpointer in `shost_priv`, which is reused elsewhere in host-facing integration.
