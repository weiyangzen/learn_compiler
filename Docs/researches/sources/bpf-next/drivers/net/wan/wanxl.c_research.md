# Research: sources/bpf-next/drivers/net/wan/wanxl.c

Source group: `group-002718-08ad87ae22e5`
Grouped report: `Docs/researches/groups/group-002718-08ad87ae22e5_research.md`

## `sources/bpf-next/drivers/net/wan/wanxl.c`
- Purpose: PCI host driver for SBE wanXL cards, loading onboard firmware, sharing descriptor/status memory with the card CPU, and exposing 1/2/4 HDLC ports.
- Important symbols/config: `struct card_status` is the shared host/card memory contract; `wanxl_puts_command()` drives PLX mailbox commands; `wanxl_intr()` handles cable, RX, and TX doorbells; `wanxl_attach()` validates supported encoding/parity; `wanxl_open()/wanxl_close()` synchronize with card firmware via doorbells and shared `STATUS_OPEN`.
- Dependencies: generic HDLC core, PCI/DMA APIs, PLX registers and ABI from `wanxl.h`, embedded firmware blob from `wanxlfw.inc`.
- Integration role: hardware backend for generic HDLC protocols; the firmware performs the actual SCC/line work while this host driver manages DMA buffers, port registration, and ioctl exposure.
- Risks/study notes: host/firmware ABI is very tight and defined by `wanxl.h` plus `wanxlfw.S`; any layout change requires coordinated rebuild. DMA mask handling is unusual: coherent DMA is temporarily constrained to 28 bits for firmware-visible shared memory, then restored to 32 bits for packet DMA.
