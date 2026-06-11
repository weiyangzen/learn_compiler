# Research: sources/bpf-next/drivers/char/xillybus/xillybus_core.c

Source group: `group-001090-a4c3646ec872`
Grouped report: `Docs/researches/groups/group-001090-a4c3646ec872_research.md`

## `sources/bpf-next/drivers/char/xillybus/xillybus_core.c`
- Purpose: main PCIe/OF Xillybus engine: interprets FPGA IDT, allocates DMA buffers, handles interrupt message protocol, and implements file operations for stream/seekable channels.
- Important symbols/config: ISR `xillybus_isr()` decodes opcodes like `RELEASEBUF`, `FIFOEOF`, `NONEMPTY`, `QUIESCEACK`; bootstrap/discovery is `xillybus_endpoint_discovery()` with a fake IDT then real IDT fetch/CRC scan; fops are `xillybus_read/write/flush/open/release/llseek/poll`.
- Dependencies/integration: relies on endpoint registers, DMA mapping, device-managed buffer lifetime, shared class helpers, and a dedicated workqueue for delayed autoflush on async downstream channels.
- Risks/study notes: locking order is explicitly documented and central to understanding correctness. Semantics are subtle around partial transfers, sync vs async channels, EOF/hangup, and nonblocking restrictions. Channel 0 is reserved as the message buffer, and discovery depends on the FPGA’s CRC-checked IDT format.
