# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/bufq/interface/ia_css_bufq_comm.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/bufq/interface/ia_css_bufq_comm.h`
Common queue-ID definitions shared across bufq code: `enum sh_css_queue_id`, queue-count constants, and the reserved queue IDs for parameter sets. This is small but important ABI/configuration metadata. Risk: the enum starts with `-1`, so signedness matters when validating IDs.
