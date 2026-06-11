# Research: sources/bpf-next/drivers/comedi/range.c

Source group: `group-001213-6160f8c4c799`
Grouped report: `Docs/researches/groups/group-001213-6160f8c4c799_research.md`

## `sources/bpf-next/drivers/comedi/range.c`
Defines exported standard range tables and implements ioctl/validation helpers for Comedi channel/range metadata. Important symbols are the global `range_*` `comedi_lrange` objects, `do_rangeinfo_ioctl()` for `COMEDI_RANGEINFO`, and `comedi_check_chanlist()` which validates channel/range indices against `range_table` or per-channel `range_table_list`; it depends on Comedi core types, `copy_to_user()`, and `comedi_internal.h`. Integration role is shared library code used by drivers and userspace-facing control paths. Risks/study notes: `comedi_check_chanlist()` deliberately ignores analog reference types and chanspec flags, so drivers needing stricter semantics must add their own validation.
