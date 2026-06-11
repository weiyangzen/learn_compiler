# Research: sources/binutils-gdb/sim/erc32/erc32.c

Source group: `group-000610-cf08f43f184a`
Grouped report: `Docs/researches/groups/group-000610-cf08f43f184a_research.md`

## `sources/binutils-gdb/sim/erc32/erc32.c`
- Purpose: models ERC32 board/control-space hardware for SIS: MEC register block, ROM/RAM backing stores, UARTs, watchdog, RTC/GPT timers, interrupt posting/acknowledge, boot-time memory sizing, and raw memory access paths (`memory_iread`, `memory_read`, `memory_write`, `sis_memory_{read,write}`).
- Important symbols/config: MEC register/bitfield constants; global device state (`mec_*`, timer state, `uart_stat_reg`, ROM/RAM arrays); `FAST_UART` and `_WIN32` change UART behavior materially; `sparclite_board`, `rom8`, `wrp`, `uben` alter RAM map, ROM timing, ROM writeability, and UART port routing.
- Dependencies/integration: called by both simulator frontends through `init_sim`, `reset`, `sim_halt`, `exit_sim`; relies on `event`, `set_int`, `now`, `wait_for_irq`, `sys_reset`, `sys_halt`, `bfd_load`, and global CPU state `sregs`; provides the memory/device side that `exec.c` instruction execution drives.
- Risks: heavy global mutable state means one simulator instance only; `SIM_LOAD` filename accumulation has no visible bounds check; several host-side behaviors are approximate rather than hardware-accurate; `get_mem_ptr`/raw memory helpers bypass protection checks; GPT scaler read path visibly tests `rtc_enabled`, which is worth verifying.
- Study notes: ASI `0xb` is required for MEC writes/UART device access; write-protection logic combines segment hit tests with `mem_blockprot`; `boot_init` hardcodes a 1 MB ROM / 4 MB RAM reset profile and also enables power-down mode.
