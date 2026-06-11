# Research: sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_qmr.h

Source group: `group-002473-c9ac1811228c`
Grouped report: `Docs/researches/groups/group-002473-c9ac1811228c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_qmr.h`
Definitions for queue entry formats, queue iterators, queue/event polling helpers, and MR/busmap constants.

- Purpose: encodes the software-visible layout of SWQEs/RWQEs/CQEs/EQEs and provides the inline ring helpers used in fast paths.
- Important symbols: `EHEA_WR_ID_*` bit allocation, `ehea_swqe`, `ehea_rwqe`, `ehea_cqe`, `ehea_eqe`, queue size constants, `hw_qeit_*`, `ehea_get_next_rwqe`, `ehea_get_swqe`, `ehea_poll_rq1`, `ehea_poll_cq`.
- Dependencies: `ehea.h`, `ehea_hw.h`, Linux prefetch helpers.
- Integration role: forms the data-plane contract between `ehea_main.c` and the queue memory allocated in `ehea_qmr.c`.
- Risks: ring logic assumes exact queue geometry and toggle-bit semantics from hardware; errors here directly corrupt RX/TX completion processing. `SWQE_HEADER_SIZE` and union layouts must stay synchronized with firmware expectations.
- Study notes: fast-path helpers aggressively prefetch next queue entries/SKB data, showing this file is performance-critical, not just structural.
