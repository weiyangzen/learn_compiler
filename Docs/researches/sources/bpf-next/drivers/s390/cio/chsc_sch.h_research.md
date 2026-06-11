# Research: sources/bpf-next/drivers/s390/cio/chsc_sch.h

Source group: `group-003156-875e7690b54f`
Grouped report: `Docs/researches/groups/group-003156-875e7690b54f_research.md`

## `sources/bpf-next/drivers/s390/cio/chsc_sch.h`
Purpose: minimal private types for the CHSC subchannel driver.

- Important symbols: `struct chsc_request` contains a completion and returned IRB; `struct chsc_private` holds the currently active request for a CHSC subchannel.
- Dependencies: relies on `struct irb` and completion infrastructure from included kernel headers elsewhere.
- Integration role: shared between CHSC subchannel IRQ, async start, and teardown paths.
- Risks: only one outstanding request per subchannel is representable.
- Study notes: the design intentionally keeps per-subchannel state tiny because most request contents live in caller-allocated page buffers.
