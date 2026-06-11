# Research: sources/bpf-next/drivers/net/fddi/skfp/h/hwmtm.h

Source group: `group-002678-603c0eb6bab1`
Grouped report: `Docs/researches/groups/group-002678-603c0eb6bab1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/h/hwmtm.h`
- Purpose/integration: hardware-module abstraction for DMA descriptors, RX/TX pipeline state, debug channels, and OS-facing helper macros around descriptor rings.
- Important symbols/deps: `struct hw_modul` holds mbuf pool, receive/transmit software pipes, queue selection state, and descriptor-area pointer; macros like `HWM_GET_TX_PHYS`, `HWM_GET_RX_USED`, `HWM_RX_CHECK` expose ring internals to OS-specific code; frame-status bits (`LOC_TX`, `LAN_TX`, `RING_DOWN`, `OUT_OF_TXD`) describe transmission outcomes.
- Risks/study notes: many macros assume AIX-style byte-reversal wrappers supplied by `osdef1st.h`; flow-control behavior changes if `HWM_NO_FLOW_CTL` is defined; this header is ABI-relevant for any OS-specific descriptor management code.
