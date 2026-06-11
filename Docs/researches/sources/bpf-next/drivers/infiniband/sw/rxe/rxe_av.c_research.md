# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_av.c

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_av.c`
- Purpose: address-vector and AH attribute conversion/validation for RoCE addressing.
- Important symbols: `rxe_init_av()`, `rxe_av_chk_attr()`, `rxe_ah_chk_attr()`, `rxe_av_from_attr()`, `rxe_av_to_attr()`, `rxe_av_fill_ip_info()`, `rxe_get_av()`.
- Dependencies: `rdma_ah_attr`, GID/GRH helpers, RXE AH/QP types, and the AH pool for UD sends.
- Integration role: bridges verbs-facing AH attributes into RXE’s internal address-vector structure used by packet preparation and send paths.
- Risks: validation is largely about GRH/SGID/network-type correctness. `rxe_get_av()` has separate paths for RC/UC, kernel/provider UD, and “old user provider” UD, so behavior is mode-sensitive.
- Study notes: pair with packet construction code and QP setup when tracing where destination MAC/IP info comes from.
