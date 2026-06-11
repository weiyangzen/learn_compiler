# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme1_rtr_masks.h

Source group: `group-001008-e4efd870c6e1`
Grouped report: `Docs/researches/groups/group-001008-e4efd870c6e1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme1_rtr_masks.h`
Extensive bitfield definitions for the `MME1_RTR` router block (`MME_RTR` prototype). It covers separate HBW and LBW arbitration for read/write request/response paths, max-credit controls, debug arbitration views, split-transaction tuning, address-range filters, regulator control/results, and scrambling enable.

Important symbols are the large families of `_ARB_*`, `_MAX_CREDIT_*`, `SPLIT_*`, `HBW_RANGE_*`, `LBW_RANGE_*`, and regulator/scrambler fields. Dependencies are paired with `mme1_rtr_regs.h`; `goya_regs.h` explicitly includes this mask header. Risks: this header is very dense and heavily repetitive, so confusing request vs response or HBW vs LBW fields is easy; the generated typo `WPLIT_WR_TST_TOLEN` must be treated as stable ABI. Study note: it is useful to compare this with `dma_nrtr_masks.h` because both represent router-style fabrics with similar split/range/regulator concepts.
