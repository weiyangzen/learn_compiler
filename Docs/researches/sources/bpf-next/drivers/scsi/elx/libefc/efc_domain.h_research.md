# Research: sources/bpf-next/drivers/scsi/elx/libefc/efc_domain.h

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_domain.h`
Purpose: exported interface for domain lifecycle, state handlers, and frame dispatch entry points.

Important symbols/configuration: prototypes for `efc_domain_alloc/free/attach/post_event`, all `__efc_domain_*` states, and `efc_domain_dispatch_frame` / `efc_node_dispatch_frame`.

Dependencies/integration: this is the public header for the domain module inside libefc.

Risks/study notes: small but structurally important; the presence of both public `efc_domain_attach()` and internal `__efc_domain_attach_internal()` signals that attach is state-machine driven, not a raw one-shot command.
