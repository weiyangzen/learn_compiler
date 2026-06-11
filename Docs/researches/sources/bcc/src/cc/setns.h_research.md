# Research: sources/bcc/src/cc/setns.h

Source group: `group-000074-152b87be3ebd`
Grouped report: `Docs/researches/groups/group-000074-152b87be3ebd_research.md`

## `sources/bcc/src/cc/setns.h`
- Purpose: compatibility shim defining `setns()` via raw syscall for older environments.
- Important symbols: macro `setns(FD, NSTYPE)`.
- Dependencies/config: assumes `_GNU_SOURCE`, `__NR_setns`, and direct syscall availability.
- Integration role: included only for old CentOS support paths.
- Risks/study notes: macro form can surprise debugging/type checking; explicitly marked as removable legacy glue.
