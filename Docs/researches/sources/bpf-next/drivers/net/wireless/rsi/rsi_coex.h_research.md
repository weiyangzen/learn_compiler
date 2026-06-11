# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_coex.h

Source group: `group-002910-b4b517340f8a`
Grouped report: `Docs/researches/groups/group-002910-b4b517340f8a_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_coex.h`
- Purpose: coexistence-mode interface definition for optional Wi-Fi/BT shared operation.
- Important symbols/config: `CONFIG_RSI_COEX` gate, `struct rsi_coex_ctrl_block`, queue count `NUM_COEX_TX_QUEUES`, and prototypes `rsi_coex_attach/detach/send_pkt/recv_pkt`.
- Integration role: lets common/main/transport code compile against coex support without embedding implementation details.
- Dependencies: `rsi_common.h` and external coex implementation not shown here.
- Risks: interface is minimal and opaque; most correctness depends on matching semantics in the hidden implementation.
- Study notes: visible call sites are in `rsi_91x_main.c`, `rsi_91x_sdio.c`, and `rsi_91x_usb.c`.
