# Research: sources/bpf-next/drivers/net/can/softing/softing.h

Source group: `group-002359-c46c016093a9`
Grouped report: `Docs/researches/groups/group-002359-c46c016093a9_research.md`

## `sources/bpf-next/drivers/net/can/softing/softing.h`
- Core Softing internal header: defines per-netdev/card state (`softing_priv`, `softing`), exported lifecycle/firmware helpers, and the DPRAM memory map/command protocol constants used by both firmware and runtime paths.
- Risks/study notes: this file is effectively the internal device ABI; correctness depends on exact DPRAM offsets, ring sizes, and flag meanings (`CMD_*`, `RES_*`, bus-state masks), so any mismatch with card firmware would be catastrophic.
