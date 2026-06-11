# Research: sources/bpf-next/fs/coda/coda_linux.c

Source group: `group-003556-0ad05c521fd9`
Grouped report: `Docs/researches/groups/group-003556-0ad05c521fd9_research.md`

## `sources/bpf-next/fs/coda/coda_linux.c`
Purpose: generic Coda helper conversions between Linux/Venus representations plus misc helpers.
Key symbols: `coda_f2s`, `coda_iscontrol`, `coda_flags_to_cflags`, `coda_inode_type`, `coda_vattr_to_iattr`, and `coda_iattr_to_vattr`.
Dependencies/integration: bridges Linux inode/iattr/timespec types and Coda protocol structs (`coda_vattr`, `coda_timespec`, open flags).
Risks/study notes: `coda_f2s` returns a static buffer, so it is only safe for transient logging. Attribute conversion intentionally uses `-1` sentinel semantics from BSD/Coda userspace.
