# Research: sources/bpf-next/drivers/s390/net/ctcm_main.h

Source group: `group-003161-8ed149032bf6`
Grouped report: `Docs/researches/groups/group-003161-8ed149032bf6_research.md`

## `sources/bpf-next/drivers/s390/net/ctcm_main.h`
- Purpose: common internal header for the CTC/MPC driver: protocol constants, channel/device data structures, busy-queue helpers, buffer helpers, and shared macros.
- Important symbols: `struct channel` is the core per-path runtime object with CCWs, IRB copy, transfer skb, queues, timers, tasklets, MPC negotiation state, and profiling counters; `struct ctcm_priv` is per-netdevice private data carrying stats, device FSM, protocol, restart timer, and RX/TX channel pointers; `struct ll_header` defines the classic CTC link-layer header.
- Configuration constants: protocol IDs `CTCM_PROTO_*`, CCW command codes, default/limit buffer sizes, timer values, read/write direction constants, and channel flag bits such as `CHANNEL_FLAGS_BUFSIZE_CHANGED`.
- Inline helpers: `ctcm_clear_busy_do()`, `ctcm_clear_busy()`, `ctcm_test_and_set_busy()` bridge driver-local busy state to the netdev queue; `ctcm_less_than()` sorts channel IDs numerically; `ctcm_checkalloc_buffer()` lazily reallocates transfer buffers when needed.
- Dependencies: includes `fsm.h`, `ctcm_dbug.h`, and `ctcm_mpc.h`; many macros assume global debug flags and MPC definitions exist.
- Integration role: shared layout contract across all `ctcm_*` source files; CCW/FSM actions mutate these structs directly, so field semantics here effectively define the driver's internal ABI.
- Risks: many fields are multiplexed across classic and MPC modes inside one struct, increasing accidental misuse risk; busy handling depends on a single bit in `tbusy` plus external queue stop/wake behavior; `ctcm_checkalloc_buffer()` frees and reallocates buffers implicitly when `CHANNEL_FLAGS_BUFSIZE_CHANGED` is set.
- Study notes: understanding `struct channel` is essential; nearly every action in the FSM and IRQ path operates by mutating a small subset of its fields.
