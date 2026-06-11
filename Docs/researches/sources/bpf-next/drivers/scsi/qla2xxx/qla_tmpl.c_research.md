# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_tmpl.c

Source group: `group-003269-3f5ce47fc13d`
Grouped report: `Docs/researches/groups/group-003269-3f5ce47fc13d_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_tmpl.c`
- Purpose: firmware-dump template executor for QLA27xx, walking a binary template and materializing a dump by reading/writing registers, RAM, queues, traces, and scratch records.
- Important symbols/config: `qla27xx_fwdt_entry_t256`..`t278` implement entry opcodes; `qla27xx_walk_template()` is the interpreter loop; `qla27xx_execute_fwdt_template()`, `qla27xx_fwdump()`, and `qla27xx_mpi_fwdump()` are the public entry points.
- Dependencies: depends on `qla_tmpl.h` for on-media template layout and opcode numbers, on `qla_def.h` for HBA/register definitions, and on many external helpers such as `qla24xx_dump_ram`, `qla24xx_pause_risc`, `qla27xx_dump_mpi_ram`, `qla2x00_post_uevent_work`.
- Integration role: consumes firmware-provided or driver-stored dump templates and populates host buffers used for firmware-dump reporting/uevents. It also updates template metadata in place with timestamp, driver version, and firmware version.
- Risks: handlers may mutate template entries when `buf` is non-NULL; failure is signaled via the sentinel `INVALID_ENTRY`; template walking without a real buffer is used for sizing, so handlers must be dual-mode safe; register writes during dump capture can affect device state.
- Study notes: the code is table-driven. Read `qla27xx_fwdt_entry_call[]`, then the validation path (`qla27xx_fwdt_template_valid()`), then the dump entry handlers grouped by resource type: I/O windows, RAM, queue snapshots, trace buffers, and conditional/template-control entries.
