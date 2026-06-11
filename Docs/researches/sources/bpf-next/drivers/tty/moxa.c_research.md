# Research: sources/bpf-next/drivers/tty/moxa.c

Source group: `group-003374-441932b2f89c`
Grouped report: `Docs/researches/groups/group-003374-441932b2f89c_research.md`

## `sources/bpf-next/drivers/tty/moxa.c`
- Purpose: MOXA Intellio multiport serial driver for board families that boot onboard firmware into shared memory and then expose tty ports backed by dual-ported RAM and firmware commands.
- Important symbols/configuration: large block of firmware/board constants for C218/C320/CP204J memory maps, firmware function codes, interrupt/status flags, queue geometry, and per-board/port structures. Driver-wide globals include `moxa_boards[]`, `moxaDriver`, `moxaTimer`, `moxa_lock`, and module parameter `ttymajor`.
- Dependencies: PCI, firmware loader (`request_firmware`), tty core, timer-based polling instead of a normal IRQ handler, MMIO via `ioremap`, and lots of low-level shared-memory register access.
- Integration role: probe maps BAR 2, identifies a free board slot, loads BIOS/firmware blobs, initializes per-port DRAM tables, registers tty devices, and starts a periodic timer that polls firmware interrupt tables and services RX/TX state. Port ops are mostly wrappers around firmware commands like `FC_EnableCH`, `FC_SetDataMode`, `FC_SetBaud`, `FC_SetFlowCtl`, and shared-memory ring-buffer accessors.
- Risks: firmware format and memory layout are effectively ABI. The loader code has many timing-dependent waits and retries. Polling-based servicing plus shared-memory rings increases risk of racey teardown or stale port state. Port lifetime is unusual: `moxa_board_deinit()` waits in a loop for ports to become uninitialized after hangup. There is a visible indentation anomaly in `moxa_shutdown()` that is harmless semantically but worth noting in review context.
- Study notes: this file mixes three concerns in one translation unit: firmware loading/board bring-up, tty frontend, and port/firmware command helpers. Start from `moxa_init_board()` and `moxa_poll()` to understand the control flow before diving into the many `MoxaPort*` helpers.
