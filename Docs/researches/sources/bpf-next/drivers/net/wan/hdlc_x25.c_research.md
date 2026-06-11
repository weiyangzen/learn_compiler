# Research: sources/bpf-next/drivers/net/wan/hdlc_x25.c

Source group: `group-002718-08ad87ae22e5`
Grouped report: `Docs/researches/groups/group-002718-08ad87ae22e5_research.md`

## `sources/bpf-next/drivers/net/wan/hdlc_x25.c`
- Purpose: X.25 over HDLC using the kernel LAPB layer as the link protocol engine.
- Important symbols/config: `struct x25_state` stores config, `up` flag, RX queue, and tasklet; LAPB callbacks are `x25_connected()/x25_disconnected()/x25_data_indication()/x25_data_transmit()`; `x25_xmit()` interprets the 1-byte X.25 pseudo-header (`X25_IFACE_*`).
- Dependencies: generic HDLC core, `lapb_*` APIs, and `x25_type_trans()` from X.25 networking support.
- Integration role: on open it registers a LAPB instance and maps line settings (`dce`, `modulo`, `window`, `t1`, `t2`, `n2`) into LAPB parameters; on RX it hands frames to `lapb_data_received()`.
- Risks/study notes: the driver mixes HDLC netdevice semantics with X.25 pseudo-header semantics; headroom and `hard_header_len=0` are tuned around LAPB adding up to 3 bytes. Tasklet-based RX delivery is older deferred-work style and worth tracking if studying modernization.
