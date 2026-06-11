# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/exp_rcv.h

Source group: `group-001980-4cecfae3f60f`
Grouped report: `Docs/researches/groups/group-001980-4cecfae3f60f_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/exp_rcv.h`
- Purpose: macros and small helpers for expected receive TIDs, KDETH field encoding, and TID-group list manipulation.
- Important symbols: TID bitfield macros (`EXP_TID_*`, `create_tid()`), KDETH field helpers (`KDETH_*`, `KDETH_GET/SET/RESET`), `struct tid_group`, `rcv_array_wc_fill()` for WC writes to `RcvArray`, and list helpers like `tid_group_add_tail()` / `tid_group_move()`.
- Dependencies: `hfi.h` for core types and device flags, Linux list/bit helpers through transitive includes.
- Integration role: shared utility layer for expected-receive allocation and header templating. `create_tid()` and KDETH setters are especially relevant to wire-visible expected receive state.
- Risks: heavy macro use means poor type checking. `rcv_array_wc_fill()` assumes WC mapping semantics and flush cadence (`flush_wc()` every 4 entries) that must stay aligned with hardware expectations.
- Study notes: understanding `KDETH_OFFSET/OM/TID/TIDCTRL` is necessary before reading the expected receive send/receive flows elsewhere.
