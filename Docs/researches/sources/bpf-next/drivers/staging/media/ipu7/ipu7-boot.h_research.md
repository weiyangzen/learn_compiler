# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-boot.h

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-boot.h`
- Purpose: public boot API for subsystem drivers.
- Important symbols: `FW_QUEUE_CONFIG_SIZE()`, boot init/release/start/stop/state prototypes.
- Integration role: thin interface consumed by ISYS/PSYS-facing code.
- Risks: none in the header itself; it exposes DMA-bearing APIs so callers must respect lifecycle ordering.
- Study notes: useful as the minimal map of the boot subsystem’s exported surface.
