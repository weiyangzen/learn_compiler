# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_resc.h

Source group: `group-002401-20a2b5cea9bb`
Grouped report: `Docs/researches/groups/group-002401-20a2b5cea9bb_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_resc.h`
- Purpose: declarations and small helpers for resource accounting, IRQ metadata, and power-of-two ring/page calculations.
- Important symbols: `struct bnge_hw_resc`, `struct bnge_hw_rings`, `struct bnge_irq`, prototypes for reservation/IRQ/default-config functions, and inline `bnge_adjust_pow_two()`.
- Dependencies/integration: included by netdev and ring-memory code; abstracts the resource state stored in `bnge_dev`.
- Risks/study notes: `bnge_adjust_pow_two()` is widely reused to translate requested descriptor counts into block counts; its “0 or 1 block becomes 1 or 2” behavior directly affects ring sizing.
