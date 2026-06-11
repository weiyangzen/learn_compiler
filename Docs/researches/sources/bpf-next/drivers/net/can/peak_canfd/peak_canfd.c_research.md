# Research: sources/bpf-next/drivers/net/can/peak_canfd/peak_canfd.c

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/peak_canfd/peak_canfd.c`
Purpose: shared PEAK uCAN protocol layer for CAN FD devices, implementing command construction, mode/timing/filter/error-counter commands, Rx message decoding, status/error handling, Tx message formatting, and generic netdev ops. Important symbols are the nominal/data bittiming tables, `pucan_*` command helpers, `peak_canfd_handle_msg[s]_list()`, `peak_canfd_start()/stop()`, `peak_canfd_start_xmit()`, and `alloc_peak_canfd_dev()`; dependencies include the PEAK uCAN wire structs from `<linux/can/dev/peak_canfd.h>` and transport callbacks supplied via `peak_canfd_priv`. Integration role: it is the protocol engine used by `peak_pciefd_main.c`, with transport hooks for command submission and Tx/Rx DMA ring management. Risks: correctness depends on firmware message sizes/types/flags, echo-slot management under lock is subtle, and queue-stop heuristics depend on both echo availability and backend DMA room. Study note: separate “uCAN protocol” logic from “PCIe DMA transport” logic when reading.
