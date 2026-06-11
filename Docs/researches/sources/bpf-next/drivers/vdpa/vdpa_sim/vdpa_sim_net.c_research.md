# Research: sources/bpf-next/drivers/vdpa/vdpa_sim/vdpa_sim_net.c

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/vdpa_sim/vdpa_sim_net.c`
Purpose: network-device frontend for the simulator. It registers a `VIRTIO_ID_NET` management device, simulates TX/RX/control virtqueues, maintains simple packet/cvq stats, and supports management-time MAC/MTU configuration.

Important symbols/configuration: `VDPASIM_NET_FEATURES` includes MAC, STATUS, MTU, CTRL_VQ, and CTRL_MAC_ADDR; `vdpasim_net_work()` loops TX->RX through an in-memory packet buffer; `receive_filter()` only accepts broadcast/multicast or destination MAC match; `vdpasim_net_get_stats()` exports vendor VQ stats through netlink; `vdpasim_net_set_attr()` supports live MAC updates via management ops.

Dependencies/integration: extends the core simulator, uses `vringh` and virtio-net UAPI structures, and plugs into `vdpa.c` vendor stats/attr netlink paths through config ops and `dev_set_attr`.

Risks: packet path is intentionally minimal and not a real network backend; control-queue parsing is limited to MAC address set; stats emission appends multiple name/value pairs into one netlink message and is size-sensitive; `receive_filter()` uses `strncmp()` on MAC bytes, which works bytewise but is semantically string-named.

Study notes: this file shows how a management device can implement `dev_set_attr` for live configuration and `get_vendor_vq_stats` for queue-specific telemetry.
