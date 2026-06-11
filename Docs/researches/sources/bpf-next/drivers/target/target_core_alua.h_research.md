# Research: sources/bpf-next/drivers/target/target_core_alua.h

Source group: `group-003356-69b828ab843c`
Grouped report: `Docs/researches/groups/group-003356-69b828ab843c_research.md`

## `sources/bpf-next/drivers/target/target_core_alua.h`
- Purpose: public ALUA header for target core. It defines the protocol constants, supported-state bits, default timing values, metadata buffer sizing, and exported function surface used by configfs code and other target-core components.
- Important symbols: ALUA access states (`ALUA_ACCESS_STATE_*`), supported-state bits (`ALUA_*_SUP`), access status values, default transition/non-optimized delays, and the extern APIs such as `core_alua_do_port_transition()`, `target_alua_state_check()`, `target_attach_tg_pt_gp()`, `core_alua_set_lba_map()`.
- Dependencies: only `target_core_base.h` directly, but the declarations assume the broader target-core object model (`se_cmd`, `se_device`, `se_lun`, ALUA group structs).
- Integration role: acts as the stable internal interface between the ALUA engine and configfs / transport / SCSI-emulation code. The numeric constants are effectively ABI-visible because userspace configfs writes and SCSI command responses depend on them.
- Visible risks: callers must use the numeric state/status constants consistently with SPC tables; the supported-state bitmask policy is split between this header and runtime checks in the C file, so drift would be subtle.
- Study notes: use this as the legend for interpreting configfs ALUA attributes and the many `switch` statements in `target_core_alua.c`.
