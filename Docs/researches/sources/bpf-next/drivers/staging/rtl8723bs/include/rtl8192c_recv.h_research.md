# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8192c_recv.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8192c_recv.h`
- Purpose/role: shared receive-path definitions inherited from older 8192C code. It defines `struct phy_stat`, `MAX_RECVBUF_SZ`, `Rx_Smooth_Factor`, and prototypes for RX descriptor translation and signal parsing.
- Risks/study: cross-chip reuse means semantics may not perfectly match 8723B hardware. Study alongside `rtl8723b_recv.h` and RX descriptor macros before changing field interpretation.
