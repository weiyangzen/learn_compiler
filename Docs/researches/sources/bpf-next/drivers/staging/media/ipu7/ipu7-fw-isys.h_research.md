# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-fw-isys.h

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-fw-isys.h`
- Purpose: exported ISYS firmware API.
- Important symbols: init/release/open/close, debug dump helpers, simple/complex command helpers, response get/put.
- Integration role: defines the surface used by higher-level ISYS stream code.
- Risks: none in the header; correctness depends on the queue/ABI contracts in the C file and ABI headers.
- Study notes: the “complex” command path is the general primitive; “simple” is just a no-payload wrapper.
