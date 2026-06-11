# Research: sources/bpf-next/drivers/scsi/scsi_debugfs.h

Source group: `group-003273-1344a58edbe2`
Grouped report: `Docs/researches/groups/group-003273-1344a58edbe2_research.md`

## `sources/bpf-next/drivers/scsi/scsi_debugfs.h`
- Purpose: tiny interface header exposing `scsi_show_rq()` to other SCSI core code.
- Important symbols: forward declarations for `struct request` and `struct seq_file`, plus `void scsi_show_rq(struct seq_file *m, struct request *rq);`.
- Dependencies: intentionally minimal to avoid dragging block / seq headers into every includer.
- Integration role: included by `scsi_lib.c` for blk-mq debugfs hook registration.
- Risks: none in the header itself; ABI is internal and tightly coupled to `scsi_debugfs.c`.
