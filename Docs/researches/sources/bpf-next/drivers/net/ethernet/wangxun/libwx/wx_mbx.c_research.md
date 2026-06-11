# Research: sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_mbx.c

Source group: `group-002673-b727bccfbb02`
Grouped report: `Docs/researches/groups/group-002673-b727bccfbb02_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_mbx.c`
Purpose: PF/VF mailbox transport for SR-IOV communication, including lock acquisition, message send/receive, ack polling, reset detection, and VF mailbox parameter initialization.

Important symbols/configuration:
- PF side: `wx_obtain_mbx_lock_pf`, `wx_write_mbx_pf`, `wx_read_mbx_pf`, `wx_check_for_{ack,msg,rst}_pf`.
- VF side: `wx_obtain_mbx_lock_vf`, `wx_write_mbx_vf`, `wx_read_mbx_vf`, `wx_read_posted_mbx`, `wx_write_posted_mbx`, `wx_check_for_{msg,rst}_vf`.
- Uses `wx->mbx` for mailbox size/address/timing and keeps a cached VF mailbox state in `wx->mbx.mailbox`.

Dependencies:
- Relies on mailbox register definitions from `wx_mbx.h` and shared MMIO helpers/macros from `wx_type.h`.
- Uses `readx_poll_timeout_atomic` for short mailbox/ack polling loops.

Integration role:
- This is the low-level SR-IOV messaging primitive; higher-level PF/VF control protocols build on top of it.
- `wx_init_mbx_params_vf` prepares VF-side state and allocates a single `vf_data_storage` object.

Risks:
- Lock acquisition is short and retry-based; heavy PF/VF contention can cause transient `-EBUSY`.
- The code assumes mailbox message size fits `mbx->size` and that caller-side message format/semantics are correct.
- `wx_init_mbx_params_vf` allocates `wx->vfinfo` even on VF side; ownership/lifetime must be handled carefully by callers.

Study notes:
- The file is transport-only: it does not interpret higher-level mailbox opcodes from `wx_mbx.h`.
- Posted mailbox helpers are the easiest path to understand the expected VF request/ack handshake.
