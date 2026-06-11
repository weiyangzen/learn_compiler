# Research: sources/bpf-next/drivers/scsi/snic/vnic_cq.h

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/snic/vnic_cq.h`
- Purpose: generic completion-queue control/register layout plus the core CQ service loop.
- Important symbols/deps: `struct vnic_cq_ctrl`, `struct vnic_cq`, and `svnic_cq_service()`; depends on `cq_desc_dec()` color-bit semantics and vNIC descriptor rings.
- Risks/study notes: callers commonly pass `-1` for `work_to_do`, which becomes “effectively unlimited” because the parameter is unsigned; servicing logic assumes color toggles only on ring wrap.
