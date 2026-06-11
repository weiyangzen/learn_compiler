# Research: sources/bpf-next/drivers/platform/surface/aggregator/ssh_packet_layer.h

Source group: `group-003077-83c503cf1918`
Grouped report: `Docs/researches/groups/group-003077-83c503cf1918_research.md`

## `sources/bpf-next/drivers/platform/surface/aggregator/ssh_packet_layer.h`
Defines `struct ssh_ptl`, the packet-layer state machine container: queue, pending set, TX/RX thread state, retransmit reaper, and upper-layer `data_received` callback. Important public API is initialization/start-stop/shutdown, packet submission/cancel, RX buffer injection, and the inline helpers `ssh_ptl_get_device()` / `ssh_ptl_tx_wakeup_transfer()`. Study this header together with the `.c` file because most correctness depends on the documented ownership split between queue, pending set, threads, and timeout work.
