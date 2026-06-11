# Research: sources/bpf-next/drivers/net/wan/wanxlfw.S

Source group: `group-002718-08ad87ae22e5`
Grouped report: `Docs/researches/groups/group-002718-08ad87ae22e5_research.md`

## `sources/bpf-next/drivers/net/wan/wanxlfw.S`
- Purpose: 68k/QUICC firmware running on the wanXL board, handling SCC setup, RX/TX descriptor processing, cable sensing, and PLX doorbell/DMA coordination.
- Important symbols/config: `_start/init` installs vectors and initializes CPM/PLX; `main` reacts to accumulated `channel_stats`; `open_port`, `close_port`, `tx`, `rx`, and `tx_end` implement the port state machine; optional PLX-DMA-based `memcpy_from_pci`/`memcpy_to_pci` support is controlled by `QUICC_MEMCPY_USES_PLX`.
- Dependencies: hardware register map of the QUICC/PLX, constants from `wanxl.h`, and host-populated shared status addresses.
- Integration role: this is the runtime peer of `wanxl.c`; the host uploads it into onboard RAM and then communicates only through mailboxes, doorbells, shared descriptors, and status fields.
- Risks/study notes: firmware-visible ABI offsets like `STATUS_*` and buffer addresses are hard-coded. Cable/status polling is driven partly by a 1 Hz PIT timer. Understanding host behavior requires reading this together with `wanxl.c` and `wanxl.h`, not in isolation.
