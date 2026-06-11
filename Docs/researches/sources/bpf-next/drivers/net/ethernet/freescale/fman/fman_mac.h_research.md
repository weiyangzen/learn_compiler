# Research: sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_mac.h

Source group: `group-002455-b82651605af1`
Grouped report: `Docs/researches/groups/group-002455-b82651605af1_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_mac.h`
Shared MAC-layer definitions and helpers used by both dTSEC and mEMAC drivers. It defines exception enums, MAC init parameters, Ethernet address helpers, pause defaults, and the software hash-table utility used for multicast/unicast filtering bookkeeping.

Important symbols/configuration:
- Address conversion macros: `ENET_ADDR_TO_UINT64`, `MAKE_ENET_ADDR_FROM_UINT64`.
- Common exception enum `fman_mac_exceptions` covering both 1G and 10G-style MACs.
- `struct fman_mac_params` carries MAC ID, parent FMan handle, and exception/event callbacks.
- Hash-table support: `struct eth_hash_entry`, `struct eth_hash_t`, `alloc_hash_table()`, `free_hash_table()`.

Dependencies/integration:
- Included by `fman_dtsec.*` and `fman_memac.*`; those files embed their own private `struct fman_mac` with this header’s shared types.
- Depends on `fman.h` for the parent FMan API and state definitions.

Risks / code notes:
- `ETH_HASH_ENTRY_OBJ(ptr)` uses `hlist_entry_safe()` even though `node` is a `struct list_head`; it may work as a container-of helper, but the choice is odd and worth verifying carefully.
- Hash helpers provide no locking; callers must serialize list updates themselves.
- `DEFAULT_RESET_ON_INIT` is false here, but concrete drivers can override behavior in their own config staging.

Study notes:
- This header is the common vocabulary between generic MAC plumbing and concrete MAC backends.
- The hash-table helpers are software mirrors of hardware filters; hardware programming happens in the concrete drivers, not here.
