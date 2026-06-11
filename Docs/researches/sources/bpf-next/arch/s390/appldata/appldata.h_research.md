# Research: sources/bpf-next/arch/s390/appldata/appldata.h

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/appldata/appldata.h`
- Purpose: common constants, record IDs, sysctl IDs, and callback-registration interface for appldata modules.
- Important symbols: `struct appldata_ops` carries sysctl state, active flag, record metadata, callback, buffer, size, owner, and two-byte EBCDIC modification level; exports `appldata_register_ops()`, `appldata_unregister_ops()`, and `appldata_diag()`.
- Dependencies: list handling, sysctl, module ownership, and DIAG transport in the base implementation.
- Integration/risk/study notes: record numbers and struct layouts are externally consumed by z/VM tooling, so they behave like a binary protocol surface.
