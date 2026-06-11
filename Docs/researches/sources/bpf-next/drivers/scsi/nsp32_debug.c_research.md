# Research: sources/bpf-next/drivers/scsi/nsp32_debug.c

Source group: `group-003249-2d78470b38af`
Grouped report: `Docs/researches/groups/group-003249-2d78470b38af_research.md`

## `sources/bpf-next/drivers/scsi/nsp32_debug.c`
- **Purpose:** Optional debug-only instrumentation: SCSI opcode pretty-printing, bus-phase/AutoSCSI-phase decoding, and a full register dump helper.
- **Important symbols/config:** Opcode tables `group_*_commands`, `show_command()`, `show_busphase()`, `show_autophase()`, and `nsp32_print_register()`.
- **Dependencies/integration:** Included directly from `nsp32.c` only when `NSP32_DEBUG` is defined; depends on `nsp32.h` register constants and `nsp32_io.h` accessors.
- **Risks:** The `commands[]` table mixes real pointers with small integer sentinel values cast to pointers (`RESERVED_GROUP`, `VENDOR_GROUP`), which is debug-only but type-unsafe and non-idiomatic. Output is `printk`-heavy and can perturb timing on an already timing-sensitive driver.
- **Study notes:** Useful for understanding intended SCSI phase sequencing; especially helpful when mapping `SCSI_EXECUTE_PHASE` bits back to human-readable events.
