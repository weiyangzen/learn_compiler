# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_register.h

Source group: `group-002493-1251688c7ceb`
Grouped report: `Docs/researches/groups/group-002493-1251688c7ceb_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_register.h`
- Purpose: register/bitfield definitions for VF admin queue, interrupt, queue tail, and RSS-related MMIO registers.
- Important symbols: `IAVF_VFINT_DYN_CTLN1(...)` and related masks drive interrupt rearming/writeback behavior in `iavf_txrx.c`; `IAVF_QRX_TAIL1` and `IAVF_QTX_TAIL1` are queue tail doorbells; ARQ/ATQ registers describe admin queue layout.
- Dependencies/configuration: relies on `IAVF_MASK()` from `iavf_type.h`; pure macro header with no code.
- Integration role: low-level ABI boundary to hardware registers used by Tx/Rx fast path and control path register programming.
- Risks: register constants are hardware-contract sensitive; misuse of shift/mask pairs or wrong index domains would corrupt interrupt/queue behavior.
- Study notes: when reading the data path, map `wr32(..., IAVF_VFINT_DYN_CTLN1(...), ...)` and `writel(..., ring->tail)` back to this file.
