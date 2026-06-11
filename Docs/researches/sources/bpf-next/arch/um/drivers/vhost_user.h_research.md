# Research: sources/bpf-next/arch/um/drivers/vhost_user.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/drivers/vhost_user.h`
- Purpose: local definition of the vhost-user protocol pieces used by UML.
- Important symbols: message/request enums, protocol feature bits, vring index masks, packed wire structs (`vhost_user_header`, `vhost_user_config`, `vhost_user_vring_*`, `vhost_user_mem_regions`, `vhost_user_msg`).
- Dependencies/integration: consumed by `virtio_uml.c` for socket protocol framing.
- Risks/study notes: `vhost_user_mem_regions` is hard-coded to `regions[2]` with a comment saying “Currently supporting 2”; actual users here only advertise one region.
