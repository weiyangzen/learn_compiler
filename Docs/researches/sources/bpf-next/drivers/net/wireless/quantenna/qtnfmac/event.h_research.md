# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/event.h

Source group: `group-002848-501025ab324e`
Grouped report: `Docs/researches/groups/group-002848-501025ab324e_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/event.h`
This is a tiny header exporting `qtnf_event_work_handler()` and pulling in `qlink.h` for event ABI types. Its integration role is to let the bus/core schedule deferred event processing without exposing event internals elsewhere. There is little standalone logic here.
