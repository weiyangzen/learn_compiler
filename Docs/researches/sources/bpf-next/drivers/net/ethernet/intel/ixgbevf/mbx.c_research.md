# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/mbx.c

Source group: `group-002525-5ead00072d10`
Grouped report: `Docs/researches/groups/group-002525-5ead00072d10_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/mbx.c`
Purpose: VF mailbox transport implementation for PF/VF communication, including polling, lock ownership, request/ack exchange, and legacy vs newer mailbox behavior.

Important symbols/configuration: `ixgbevf_poll_mbx`, `ixgbevf_write_mbx`, `ixgbevf_poll_for_msg/ack`, `ixgbevf_obtain_mbx_lock_vf`, `ixgbevf_read_mbx_vf`, `ixgbevf_write_mbx_vf`, and exported ops tables `ixgbevf_mbx_ops` / `ixgbevf_mbx_ops_legacy`. Timeout/delay come from `hw->mbx.timeout` and `hw->mbx.udelay`.

Dependencies: register access helpers from `vf.h`; mailbox bit definitions from `mbx.h`; Linux delay helpers. Used indirectly by higher-level MAC operations in `vf.c`.

Integration role: low-level synchronization layer under all PF-mediated VF operations such as reset, MAC/VLAN programming, queue queries, feature/API negotiation, and link-state queries.

Risks: busy-wait polling with udelays, subtle read-to-clear semantics cached through `hw->mbx.vf_mailbox`, and behavior differences between legacy and current mailbox protocols. Lock release responsibility is embedded in write paths and easy to misuse if ops are mixed incorrectly.

Study notes: compare modern `write/read` flow with legacy variants; the main distinction is how lock release and ACK handling are encoded in `VFMAILBOX`.
