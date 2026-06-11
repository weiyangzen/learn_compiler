# Research: sources/bpf-next/drivers/net/can/softing/softing_platform.h

Source group: `group-002359-c46c016093a9`
Grouped report: `Docs/researches/groups/group-002359-c46c016093a9_research.md`

## `sources/bpf-next/drivers/net/can/softing/softing_platform.h`
- Shared platform-data contract for Softing frontends: identifies card type, frequency/bit-timing limits, DPRAM layout/firmware image metadata, and board-specific reset/IRQ toggles.
- Risks/study notes: this header is the bridge between enumerators like `softing_cs.c` and the generic driver; wrong firmware offsets/addresses would break boot irrecoverably.
