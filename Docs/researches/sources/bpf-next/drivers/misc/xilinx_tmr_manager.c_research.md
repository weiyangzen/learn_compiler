# Research: sources/bpf-next/drivers/misc/xilinx_tmr_manager.c

Source group: `group-002313-51ef5b2dde32`
Grouped report: `Docs/researches/groups/group-002313-51ef5b2dde32_research.md`

## `sources/bpf-next/drivers/misc/xilinx_tmr_manager.c`
- Purpose: platform driver for Xilinx TMR Manager IP, configuring recovery/break behavior and registering error/reset callbacks with MicroBlaze manager support.
- Important symbols: `struct xtmr_manager_dev`, `xtmr_manager_init()`, sysfs attributes `errcnt` and `dis_block_break`, plus callbacks `xmb_manager_update_errcnt()` and `xmb_manager_reset_handler()`.
- Dependencies/config: requires DT `compatible = "xlnx,tmr-manager-1.0"` and `xlnx,magic1`; uses `asm/xilinx_mb_manager.h` for `xmb_manager_register()`.
- Integration role: on probe it maps MMIO, stores physical base, programs SEMIMR/CR/BDIR, then registers callback metadata so external break-handling code can block break, clear faults, and increment stats.
- Risks/study notes: there is no visible remove/unregister path for the external registration; `err_cnt` is a plain counter with no locking; `dis_block_break_store()` parses input but always clears the block-break bit regardless of value. Start with `xtmr_manager_init()` and the sysfs attributes.
