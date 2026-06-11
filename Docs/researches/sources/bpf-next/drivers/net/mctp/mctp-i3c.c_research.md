# Research: sources/bpf-next/drivers/net/mctp/mctp-i3c.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mctp/mctp-i3c.c`
Purpose: MCTP-over-I3C transport binding using a bus-level `net_device` plus per-endpoint `i3c_device` objects. RX is interrupt-driven through IBI; TX is single-queued through a kernel thread.

Important symbols/config: `MCTP_I3C_MAXBUF`, `PID_SIZE`, `MCTP_I3C_MINMTU/MAXMTU`, `I3C_MDB_MCTP`, `I3C_DCR_MCTP`, OF property `mctp-controller`. `mctp_i3c_internal_hdr` is an internal synthetic L2 header carrying 48-bit provisioned IDs for routing TX requests.

Dependencies/integration: Uses I3C core (`i3c_device_request_ibi`, `i3c_device_do_xfers`, bus notifiers, `i3c_for_each_bus_locked`) and MCTP core registration with `MCTP_PHYS_BINDING_I3C`. Bus discovery is split: controller buses come from notifier/property matching, while endpoints bind via `I3C_CLASS(I3C_DCR_MCTP, NULL)`.

Risks: Only IBI mode is supported; no polling fallback. TX queue depth is effectively one skb (`tx_skb`), so backpressure is aggressive. PID-based addressing is internal-only and hidden behind header ops; readers need to understand that `hard_header_len` is not on-wire. Study notes: read `mctp_i3c_bus_add`, `mctp_i3c_setup`, `mctp_i3c_read`, and `mctp_i3c_xmit` together.
