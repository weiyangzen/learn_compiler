# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_cccb.h

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_cccb.h`
Header for client CCBs. `struct pvr_cccb` holds control/data FW objects, mappings, FW addresses, size, current write offset, and wrap mask; inline helpers calculate command+header size and whether a command sequence can ever fit in half the buffer. Integration role is defining the producer-visible queue contract used by contexts/queues. Study note: the “half the CCCB capacity” rule in `pvr_cccb_cmdseq_can_fit()` is a design constraint to simplify fencing/wrap handling, not a hardware limit.
