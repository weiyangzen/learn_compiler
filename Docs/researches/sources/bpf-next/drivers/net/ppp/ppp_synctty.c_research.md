# Research: sources/bpf-next/drivers/net/ppp/ppp_synctty.c

Source group: `group-002703-3266af937140`
Grouped report: `Docs/researches/groups/group-002703-3266af937140_research.md`

## `sources/bpf-next/drivers/net/ppp/ppp_synctty.c`
Purpose: PPP line discipline/channel driver for synchronous, frame-oriented TTY devices (e.g. synchronous HDLC). Unlike `ppp_async.c`, it passes complete PPP frames without octet stuffing/FCS work.

Important symbols/configuration:
- `struct syncppp` mirrors the async driver structurally but omits incremental byte-stuffing state.
- `ppp_sync_ldisc` registers line discipline `N_SYNC_PPP`.
- `ppp_sync_txmunge()` conditionally applies protocol compression and prepends A/C bytes for outbound frames.
- `ppp_sync_input()` treats each receive callback as one whole frame, strips optional A/C bytes, validates minimum protocol-field shape, and queues to a tasklet.
- `ppp_sync_process()` forwards queued frames or errors to generic PPP and drives output wakeups.

Dependencies:
- TTY line-discipline APIs and generic PPP channel API.
- Uses async-map ioctls only for compatibility with userland expectations; synchronous PPP does not use ACCMs.

Integration role:
- Similar architectural role to `ppp_async.c`, but suited for device drivers that already frame packets.

Risks:
- TX path uses `spin_trylock_bh()` and simple packet ownership flags; fairness/progress depends on TTY wakeups.
- Receive path encodes errors as zero-length skbs queued to the tasklet, which is compact but non-obvious.
- Partial TTY writes are handled by leaving `tpkt` in place; frame-oriented drivers must cooperate correctly.

Study notes:
- Compare this file against `ppp_async.c` to see what generic PPP expects from a channel driver versus what is medium-specific.
- `SC_LOG_INPKT` / `SC_LOG_OUTPKT` paths are debug-only aids and may be useful for tracing frame formatting.
