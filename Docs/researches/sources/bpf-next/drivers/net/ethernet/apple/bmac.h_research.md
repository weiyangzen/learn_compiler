# Research: sources/bpf-next/drivers/net/ethernet/apple/bmac.h

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/apple/bmac.h`
- Purpose: register map and bit definitions for the Apple “Big Mac” controller.
- Important symbols: offsets like `XIFC`, `STATUS`, `TXCFG`, `RXCFG`, `BHASH*`; interrupt/status masks such as `RxErrorMask`, `TxErrorMask`, `EnableNormal`; MAC control bits like `TxMACEnable`, `RxMACEnable`, `RxPromiscEnable`, `RxHashFilterEnable`.
- Dependencies/integration: consumed directly by `bmac.c` for chip reset, FIFO setup, interrupt masking, multicast hash programming, and MAC address loading.
- Study notes: this header is the hardware contract for `bmread()`/`bmwrite()`. The status/interrupt bits are shared between `STATUS` and `INTDISABLE`, which explains the driver’s read-to-clear and mask programming style.
