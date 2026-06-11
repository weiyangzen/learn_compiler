# Research: sources/bpf-next/drivers/s390/cio/isc.c

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/isc.c`
- Purpose: reference-counted registration of I/O interruption subclasses.
- Important symbols: `isc_register`, `isc_unregister`, static `isc_refs[]`, `isc_ref_lock`.
- Dependencies: `system_ctl_set_bit/clear_bit` from s390 control-register support.
- Integration role: central bookkeeping so multiple drivers can share ISC numbers safely.
- Risks: `isc_unregister()` only warns on misuse; it does not hard-fail. Callers must serialize registration lifetimes correctly and avoid interrupt-context use.
- Study notes: simple file, but it underpins EADM/QDIO interrupt enablement.
