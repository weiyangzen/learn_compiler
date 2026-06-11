# Research: sources/bpf-next/drivers/scsi/qla4xxx/ql4_83xx.c

Source group: `group-003269-3f5ce47fc13d`
Grouped report: `Docs/researches/groups/group-003269-3f5ce47fc13d_research.md`

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_83xx.c`
- Purpose: 83xx/8042-specific low-level support for indirect register access, flash access, IDC/driver locking, reset/restart sequencing, firmware bootstrap, interrupt control, and pause-frame handling.
- Important symbols/config: `qla4_83xx_rd/wr_reg[_indirect]`, flash lock/read helpers, `qla4_83xx_drv_lock`, `qla4_83xx_need_reset_handler`, reset-template processing (`qla4_83xx_process_reset_template` and opcode handlers), `qla4_83xx_start_firmware`, interrupt enable/disable helpers, `qla4_83xx_isp_reset`.
- Dependencies: `ql4_def.h`/`ql4_83xx.h` constants and struct layouts, `isp_ops` callbacks, flash/bootloader/reset-template data stored in device flash, and helper functions defined elsewhere such as `qla4_8xxx_device_bootstrap`, `qla4_8xxx_get_minidump`, `qla4_8xxx_ms_mem_write_128b`.
- Integration role: hardware-specific backend used by the generic qla4xxx driver through `isp_operations`; it owns the 83xx reset state machine and the template-driven restart path.
- Risks: heavy hardware side effects; lock and timeout logic is subtle; reset-template checksum logic appears counterintuitive and should be read carefully; many flows assume flash/register reads succeed and keep mutable state in `ha->reset_tmplt`.
- Study notes: break it into subsystems: register windows, flash/ROM access, IDC lock/reset ownership, reset-template interpreter, firmware start, then interrupt/pause-control routines.
