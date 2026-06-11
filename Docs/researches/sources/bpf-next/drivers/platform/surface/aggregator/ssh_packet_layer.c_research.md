# Research: sources/bpf-next/drivers/platform/surface/aggregator/ssh_packet_layer.c

Source group: `group-003077-83c503cf1918`
Grouped report: `Docs/researches/groups/group-003077-83c503cf1918_research.md`

## `sources/bpf-next/drivers/platform/surface/aggregator/ssh_packet_layer.c`
Implements the SSAM SSH packet transport layer on top of `serdev`: queueing, prioritized transmit, ACK/NAK handling, RX parsing, retransmit timeouts, cancellation, shutdown, and packet lifetime via `kref`. Key knobs are `SSH_PTL_MAX_PACKET_TRIES`, `SSH_PTL_TX_TIMEOUT`, `SSH_PTL_PACKET_TIMEOUT`, `SSH_PTL_MAX_PENDING=1`, RX/FIFO sizes, plus `CONFIG_SURFACE_AGGREGATOR_ERROR_INJECTION` hooks that can drop/corrupt frames or fail writes for test coverage. Integration points are `sshp_parse_frame()`, `serdev_device_write_buf()`, control-packet cache helpers, and upper-layer callbacks in `ssh_packet_ops`/`ssh_ptl_ops`; the highest-risk areas are the lock/barrier-heavy state machine and a visible shutdown bug where pending packets are moved onto `complete_q` via `pending_node` and never populate `complete_p`, which makes the later completion walks inconsistent.
