# Research: sources/bpf-next/arch/powerpc/platforms/powernv/vas-window.c

Source group: `group-000848-744185310d6d`
Grouped report: `Docs/researches/groups/group-000848-744185310d6d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/vas-window.c`
Purpose: main VAS window lifecycle and register programming implementation, covering RX/TX window open/close, MMIO/paste mapping, credit return, PSWID encoding use, and user API registration. Key areas are `init_winctx_regs()`, `vas_rx_win_open()`, `vas_tx_win_open()`, `vas_win_close()`, `vas_paste_crb()`, and the internal `set_vinst_win()`/`clear_vinst_win()` tables.

Dependencies/integration: depends on `vas.h` register definitions, platform instance discovery from `vas.c`, tracepoints, debugfs helpers, user-window mm context helpers, and low-level paste/copy instructions. Risks are high: many hardware register fields are hand-packed, close/poll loops can block indefinitely if hardware misbehaves, and the code assumes strong invariants around receive-window pairing, credits, and user-fault support.
