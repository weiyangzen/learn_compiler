# Research: sources/bpf-next/drivers/net/can/peak_canfd/Kconfig

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/peak_canfd/Kconfig`
Purpose: Kconfig entry for PEAK-System PCIe FD cards. Important configuration is simply `depends on PCI` with module support as `peak_pciefd`. Integration role: enables the PEAK-specific SocketCAN stack in this directory. Study note: all interesting behavior lives in `peak_canfd.c` and `peak_pciefd_main.c`.
