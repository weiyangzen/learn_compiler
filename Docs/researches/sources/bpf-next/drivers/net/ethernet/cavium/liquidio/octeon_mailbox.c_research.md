# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_mailbox.c

Source group: `group-002426-c39d5d394b2f`
Grouped report: `Docs/researches/groups/group-002426-c39d5d394b2f_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_mailbox.c`
- Purpose: implements PF/VF mailbox transport and mailbox command processing for LiquidIO devices.
- Important flow: `octeon_mbox_read()` reads one 64-bit mailbox word, advances mailbox state machine, ACKs reads, and flags protocol errors; `octeon_mbox_write()` waits for signal/ACK handshakes and serializes multiword messages; `octeon_mbox_process_message()` dispatches completed request/response handling.
- Commands handled: `OCTEON_VF_ACTIVE` returns driver version and PF/VF handshake word; `OCTEON_VF_FLR_REQUEST` triggers `pcie_flr()` on the owning VF device; `OCTEON_PF_CHANGED_VF_MACADDR` forwards MAC-change notification for VFs; `OCTEON_GET_VF_STATS` aggregates queue stats into `struct oct_vf_stats`.
- Dependencies/integration: uses `octeon_mbox` state from the header, queue stats from `octeon_iq.h` / `octeon_droq.h`, version constants from common headers, and PF/VF device helpers such as `octeon_pf_changed_vf_macaddr()`.
- Risks: mailbox protocol is stateful and uses polling waits with bounded retries; incorrect state transitions or missed ACK/SIG values push the mailbox into `OCTEON_MBOX_STATE_ERROR`. `schedule_timeout_uninterruptible()` loops make mailbox progress latency-sensitive.
- Study notes: the transport is half control-plane, half state machine; response callbacks are only invoked from `octeon_mbox_process_message()`, not directly from the read path.
