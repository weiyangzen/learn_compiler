# Research: sources/bpf-next/drivers/net/can/kvaser_pciefd/kvaser_pciefd_core.c

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/kvaser_pciefd/kvaser_pciefd_core.c`
Purpose: main PCIe SocketCAN driver for Kvaser KCAN-based boards, covering PCI probe/remove, board/DMA setup, per-channel netdev lifecycle, register programming, IRQ handling, Rx packet decode, Tx FIFO writes, and CAN state/error transitions. Key symbols are the large register/bitfield map, `kvaser_pciefd_driver_data` variants for Altera/SF2/Xilinx, DMA map writers, packet structs, `kvaser_pciefd_*_packet()` handlers, and `kvaser_pciefd_probe()`; dependencies are PCI, devlink hooks, coherent DMA, SocketCAN helpers, timers/completions, and per-platform address/IRQ layouts from `kvaser_pciefd.h`. Integration role: binds device IDs to backend-specific register maps and exposes one candev per firmware-reported channel; risks include tight firmware/protocol coupling, complex reset/flush sequencing, DMA packet size validation, completion timeout paths, and concurrency around echo indices/BQL/interrupt-driven state changes. Study notes: trace bus-on/flush/status handshakes first, then the DMA Rx format parser and ACK/echo accounting, because those define most observable behavior.
