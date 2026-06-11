# Research: sources/bpf-next/drivers/crypto/chelsio/chcr_core.c

Source group: `group-001233-702daade05e1`
Grouped report: `Docs/researches/groups/group-001233-702daade05e1_research.md`

## `sources/bpf-next/drivers/crypto/chelsio/chcr_core.c`
Driver/core lifecycle layer for the Chelsio crypto ULD: it registers with `cxgb4`, tracks active/inactive devices, round-robins assignments via `assign_chcr_device()`, dispatches CPL completions in `cpl_fw6_pld_handler()`, and starts/stops crypto algorithm registration on adapter state transitions. Important symbols are `drv_data`, `work_handlers`, `chcr_uld_info`, `chcr_dev_init/add/move`, `detach_work_fn`, and the module init/exit paths; response handling hands firmware completions back to `chcr_handle_resp()`. Dependencies are Chelsio lower-layer driver interfaces (`cxgb4_register_uld`, `cxgb4_crypto_send`, adapter state events) and `chcr_algo.c` registration/completion entry points. Main risks are global shared state and detach ordering: inflight requests, delayed detach retries, and `last_dev` rotation must stay coherent under concurrent device events.
