# Research: sources/bpf-next/net/sunrpc/xprtrdma/ib_client.c

Source group: `group-004146-af056b63ab32`
Grouped report: `Docs/researches/groups/group-004146-af056b63ab32_research.md`

## `sources/bpf-next/net/sunrpc/xprtrdma/ib_client.c`
Purpose: registers an `ib_client` to track RDMA device add/remove events and fan out device-removal notifications to rpcrdma users.

Important symbols/configuration:
- Per-device state: `struct rpcrdma_device` with `kref`, removal flag, `xarray` of notification registrations, and completion.
- Public API: `rpcrdma_rn_register`, `rpcrdma_rn_unregister`.
- IB client callbacks: `rpcrdma_add_one`, `rpcrdma_remove_one`.
- Module lifecycle helpers: `rpcrdma_ib_client_register`, `rpcrdma_ib_client_unregister`.

Dependencies/integration role:
- Uses `ib_set_client_data` / `ib_get_client_data` to hang rpcrdma-private state off each `ib_device`.
- Notifications carry `struct rpcrdma_notification` callbacks used elsewhere to unwind hardware-dependent resources before device removal completes.

Risks:
- Removal path sets `RPCRDMA_RD_F_REMOVING`, invokes all callbacks, then waits for outstanding registrants via `kref`; leaks or missed unregisters would stall teardown.
- Registration fails once removal has started, returning `-ENETUNREACH`.

Study notes:
- This is infrastructure, not data-path code.
- The core invariant is: device removal must not finish until all registered transport users have acknowledged and dropped refs.
