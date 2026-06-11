# Research: sources/bpf-next/drivers/net/fddi/skfp/h/targetos.h

Source group: `group-002679-4b7ba8dc515b`
Grouped report: `Docs/researches/groups/group-002679-4b7ba8dc515b_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/h/targetos.h`
Purpose: Linux-specific OS adaptation header, defining PCI/FDDI compatibility constants, address macros, ioctl interface, and per-adapter OS-private state.

- Important symbols: `ADDR(a)` MMIO/PIO address calculation macro; `struct s_smt_os` / `skfddi_priv`; ioctl payload `struct s_skfp_ioctl`; private ioctl commands `SKFP_GET_STATS`, `SKFP_CLR_STATS`; queue and buffer limits like `MAX_TX_QUEUE_LEN`, `MAX_FRAME_SIZE`.
- Configuration: `MEM_MAPPED_IO` changes `ADDR(a)` from simple pointer arithmetic to a banked PIO sequence using `B0_RAP`. `PCI` enables `NDD_TRACE`.
- Dependencies: Linux headers `asm/io.h`, `linux/netdevice.h`, `linux/fddidevice.h`, `linux/skbuff.h`, `linux/pci.h`, plus local `hwmtm.h`. It also redefines some FDDI/PCI constants that comments say should live in kernel headers.
- Integration role: bridges generic SMT/HWM code to Linux driver data: `net_device`, `pci_dev`, DMA-shared memory, skb queueing, local fallback RX buffer, spinlock, and embedded `struct hw_modul hwm`.
- Risks: `struct pci_dev pdev` is embedded by value, not as a pointer; that is unusual and any copy/lifetime assumptions must match the rest of the driver. `ADDR(a)` has side effects in non-MMIO mode, so callers must avoid repeated evaluation patterns.
- Study notes: pair this with `targethw.h`: `smc->os.*` lives here, `smc->hw.*` there. `hwmtm.c` depends on both sides through `smc`.
