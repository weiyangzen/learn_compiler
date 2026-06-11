# Research: sources/bpf-next/net/tipc/discover.c

Source group: `group-004149-c024881aa93f`
Grouped report: `Docs/researches/groups/group-004149-c024881aa93f_research.md`

## `sources/bpf-next/net/tipc/discover.c`
- Purpose: bearer-level discovery and address-trial logic for establishing links to peers.
- Important symbols/config: `struct tipc_discoverer`; timer intervals `TIPC_DISC_INIT/FAST/SLOW`; message builders `tipc_disc_init_msg()` and `tipc_disc_msg_xmit()`; receive path `tipc_disc_rcv()`; lifecycle APIs `tipc_disc_create/reset/delete()`.
- Dependencies/integration: depends on bearer media address conversion, node address trial/selection, node duplicate detection, bearer transmit, and namespace state such as `trial_addr`, `addr_trial_end`, and network ID.
- Risks: timer-driven resend logic and address-trial transitions are stateful; discovery messages are only sanity-checked structurally here, not authenticated; duplicate-address handling is advisory (`disc_dupl_alert()`), not recovery.
- Study notes: trial mode uses `DSC_TRIAL_MSG`/`DSC_TRIAL_FAIL_MSG` before a node commits to an address; resend interval doubles up to fast/slow caps depending on whether links exist.
