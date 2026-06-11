# Research: sources/bpf-next/drivers/net/ethernet/microsoft/mana/hw_channel.c

Source group: `group-002597-328aa1e361e3`
Grouped report: `Docs/researches/groups/group-002597-328aa1e361e3_research.md`

## `sources/bpf-next/drivers/net/ethernet/microsoft/mana/hw_channel.c`

- Purpose: implements the HWC (hardware control channel) over GDMA queues, including bootstrap, request/response tracking, CQ/EQ callbacks, RX/TX WQE preparation, and teardown.
- Important symbols: inflight message allocator `mana_hwc_get_msg_index`/`_put_msg_index`; response validation/dispatch `mana_hwc_handle_resp`; event handler `mana_hwc_init_event_handler`; RX/TX completion handlers; channel construction helpers `mana_hwc_create_*`; bootstrap sequence `mana_hwc_create_channel` -> `mana_hwc_init_queues` -> `mana_hwc_establish_channel` -> `mana_hwc_test_channel`; request API `mana_hwc_send_request`.
- Dependencies: GDMA queue APIs from `gdma_main.c`, shared-memory control via `mana_smc_setup_hwc`/`teardown_hwc`, MANA/RDMA service callbacks, and many protocol structs from `net/mana/gdma.h`, `mana.h`, and `hw_channel.h`.
- Integration role: this is the control-plane transport used by `mana_gd_send_request` and therefore by most device management commands. It also receives init/reconfig/service events that populate queue IDs, device capabilities, and link/service notifications.
- Risks: concurrency and lifetime are delicate. Message IDs are semaphore-limited and bitmap-tracked; completions must repost RX WQEs before `complete()` to avoid starvation; response buffers are reused immediately after repost; protocol correctness depends on HWC event ordering during bootstrap. Timeout handling in `mana_hwc_send_request` intentionally collapses future waits to `1ms` after a miss, which is good for recovery but can amplify transient failures.
- Study notes: understand the protocol in two halves: bootstrapping via EQ events (`GDMA_EQE_HWC_INIT_*`) and steady-state request/response via SQ/RQ/CQ. `mana_hwc_send_request` is the key synchronous facade; everything else exists to make that safe and fast.
