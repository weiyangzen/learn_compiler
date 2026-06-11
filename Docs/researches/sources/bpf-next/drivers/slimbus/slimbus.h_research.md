# Research: sources/bpf-next/drivers/slimbus/slimbus.h

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/slimbus/slimbus.h`
- Purpose: private SLIMbus framework header for controller/runtime internals not provided by the public `linux/slimbus.h`.
- Important symbols: message type/code/header macros; `struct slim_msg_txn`; helper txn constructors (`DEFINE_SLIM_*_TXN`); `struct slim_sched`, `struct slim_stream_runtime`, `struct slim_controller`; inline helpers `slim_tid_txn()` and `slim_ec_txn()` classify transactions needing TIDs or element codes.
- Dependencies/config: includes kernel core headers plus public `linux/slimbus.h`; many drivers in this subset share these constants and internal structs.
- Integration role: the glue contract between SLIMbus core logic (`sched.c`, `stream.c`) and controller drivers such as Qualcomm NGD.
- Risks: duplicated `SLIM_CL_PER_SUPERFRAME` define appears twice; consumers must interpret `rl`/header packing exactly as documented here or message formatting breaks.
- Study notes: read this first if decoding the other SLIMbus files; it establishes the internal state machines for ports, channels, scheduling, and controller callbacks.
