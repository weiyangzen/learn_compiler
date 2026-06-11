# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/bufq/interface/ia_css_bufq.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/bufq/interface/ia_css_bufq.h`
Public buffer-queue API for host↔SP communication. It covers dynamic buffer-type to queue-ID mapping, queue module init/deinit, host-to-SP buffer enqueue, SP-to-host dequeue, PSYS/ISYS event enqueue/dequeue, tagger command enqueue, and queue-state dumping. Integration role is runtime messaging and buffer ownership transfer. Study note: queue IDs are not caller-stable; callers should query/map rather than hard-code them.
