# Research: sources/bpf-next/drivers/misc/xilinx_tmr_inject.c

Source group: `group-002313-51ef5b2dde32`
Grouped report: `Docs/researches/groups/group-002313-51ef5b2dde32_research.md`

## `sources/bpf-next/drivers/misc/xilinx_tmr_inject.c`
- Purpose: simple platform driver for Xilinx TMR Inject IP, intended to trigger MicroBlaze/TMR fault injection from software.
- Important symbols: `struct xtmr_inject_dev`, MMIO accessors, `xtmr_inject_init()` for programming control/address/instruction injection registers, and `xtmr_inject_set()` which calls `xmb_inject_err()` when debugfs receives `1`.
- Dependencies/config: requires DT `compatible = "xlnx,tmr-inject-1.0"` and `xlnx,magic`; uses `asm/xilinx_mb_manager.h`, fault-injection helpers, module param `inject_request`, and debugfs.
- Integration role: probe maps MMIO, validates the magic value, initializes hardware, then creates a global debugfs tree `xtmr_inject/inject_fault/...` used to trigger injections.
- Risks/study notes: `dbgfs_root` is global rather than per-device, so multiple instances would contend; remove only tears down debugfs and does not actively disable hardware state; study `xtmr_inject_init()` and the debugfs plumbing first.
