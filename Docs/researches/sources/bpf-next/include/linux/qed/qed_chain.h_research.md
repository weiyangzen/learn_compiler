# Research: sources/bpf-next/include/linux/qed/qed_chain.h

Source group: `group-003804-a078b0bd23d5`
Grouped report: `Docs/researches/groups/group-003804-a078b0bd23d5_research.md`

## `sources/bpf-next/include/linux/qed/qed_chain.h`
Generic ring/chain abstraction used by the driver for FW-facing queues, supporting three storage modes (`NEXT_PTR`, `SINGLE`, `PBL`) and either 16-bit or 32-bit producer/consumer indices. Key symbols are `struct qed_chain`, `qed_chain_init_params`, capacity/page macros (`USABLE_ELEMS_PER_PAGE`, `QED_CHAIN_PAGE_CNT`), and the inline fast-path operations (`qed_chain_produce`, `consume`, `reset`, `set_prod`, `get_last_elem`). Dependencies are kernel helpers and `common_hsi.h` for `regpair`; integration role is foundational queue management beneath higher-level ETH/storage/RDMA rings. Main risks are wraparound/page-skip correctness, the power-of-two assumption in `qed_chain_set_prod`, and mode-specific unusable elements; study the page-advance and skip macros carefully before modifying queue sizing or producer math.
