# Research: sources/bpf-next/include/media/dvb_ca_en50221.h

Source group: `group-003826-e345f79e0413`
Grouped report: `Docs/researches/groups/group-003826-e345f79e0413_research.md`

## `sources/bpf-next/include/media/dvb_ca_en50221.h`
Purpose: kernel CA interface contract for EN50221 CAM slots. Important symbols: poll/IRQ flag macros, CAM change constants, `struct dvb_ca_en50221`, IRQ notification helpers, and init/release APIs. Dependencies: DVB adapter/device core and CA userspace ABI from `<linux/dvb/ca.h>`. Risks/study notes: comments explicitly allow concurrent access across different slots but not within one slot, so per-slot locking discipline belongs in driver implementations behind the callback table.
