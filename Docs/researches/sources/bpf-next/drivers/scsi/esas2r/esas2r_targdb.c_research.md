# Research: sources/bpf-next/drivers/scsi/esas2r/esas2r_targdb.c

Source group: `group-003200-4b097870b141`
Grouped report: `Docs/researches/groups/group-003200-4b097870b141_research.md`

## `sources/bpf-next/drivers/scsi/esas2r/esas2r_targdb.c`
- Purpose: in-memory target database management for discovered RAID virtual targets and pass-through devices.
- Important symbols: initialization/reporting helpers `esas2r_targ_db_initialize`, `esas2r_targ_db_remove_all`, `esas2r_targ_db_report_changes`; constructors `esas2r_targ_db_add_raid`, `esas2r_targ_db_add_pthru`; lookup helpers by SAS address, identifier, virtual ID, and next-present target; count helper `esas2r_targ_db_get_tgt_cnt`.
- Dependencies: adapter target-table bounds (`targetdb`, `targetdb_end`), target state/flag constants (`TS_*`, `TF_*`), discovery context fields, and notification hook `esas2r_target_state_changed()`.
- Integration role: discovery code populates this database; `esas2r_main.c` consumes change notifications to add/remove Linux SCSI devices; ioctl code queries it for CSMI/HBA address translation.
- Risks: some lookups iterate without locking, so callers must know whether they need `mem_lock`; identity reuse for pass-through devices is based on opaque identifier bytes and length only, so correctness depends on stable firmware-provided identifiers.
- Study notes: the distinction between `target_state`, `buffered_target_state`, and `new_target_state` matters: changes are buffered and later reported so hotplug notifications are coalesced outside lower-level discovery code.
