# Research: sources/bpf-next/drivers/infiniband/hw/bnxt_re/qplib_rcfw.c

Source group: `group-001973-36d7250b46ca`
Grouped report: `Docs/researches/groups/group-001973-36d7250b46ca_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/qplib_rcfw.c`
- Purpose: firmware command/response transport for RDMA control-plane operations. It allocates and drives CMDQ/CREQ rings, maps doorbells/mailboxes, sends commands, waits for completions, detects firmware stalls, and dispatches async/error events.
- Important symbols/configuration: `bnxt_qplib_rcfw_send_message()` is the public send path; `__send_message()` posts CMDQ entries; `__wait_for_resp()`, `__poll_for_resp()`, and `__block_for_resp()` provide different completion strategies; `bnxt_qplib_service_creq()` drains CREQ entries; `bnxt_qplib_init_rcfw()` / `bnxt_qplib_deinit_rcfw()` initialize/deinitialize firmware state; `bnxt_qplib_enable_rcfw_channel()` maps BARs and starts IRQ/tasklet processing.
- Dependencies: depends on queue memory from `qplib_res`, command layouts from `roce_hsi.h`/`qplib_tlv.h`, and higher-layer async handlers supplied by `main.c`. It also owns the qpid-to-handle lookup table used when CREQ async events reference QPs.
- Integration role: all slow-path object operations from qplib flow through here. `qplib_fp.c` and other control-path code build command structs, but this file owns the cookie table, ring-space accounting, response copying, wakeups, and the special handling for detached or stalled firmware.
- Risks: timeout and recovery behavior is nuanced. `bnxt_qplib_map_rc()` intentionally treats some destroy-like opcodes as success after device detach, but not after suspected stall. Cookie reuse, waiter-liveness, and the internal “destroy timed-out AH” path are race-prone areas. CREQ processing updates `last_seen` and frees shadow entries under lock, so ordering and memory barriers matter.
- Study notes: first trace one normal non-blocking command from `__send_message_basic_sanity()` through `__send_message()` and `bnxt_qplib_service_creq()`. Then study the three wait modes and how firmware-stall detection escalates. The CREQ handler also doubles as async QP/function-event delivery, not just command completion.
