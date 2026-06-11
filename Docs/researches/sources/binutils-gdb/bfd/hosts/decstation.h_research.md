# Research: sources/binutils-gdb/bfd/hosts/decstation.h

Source group: `group-000139-4e0d5ded2a42`
Grouped report: `Docs/researches/groups/group-000139-4e0d5ded2a42_research.md`

## `sources/binutils-gdb/bfd/hosts/decstation.h`
- Purpose: host-parameter shim for DECstation/MIPS traditional core-file handling in BFD.
- Important symbols/configuration: maps OS VM constants to BFD host macros: `HOST_PAGE_SIZE=NBPG`, `HOST_MACHINE_ARCH=bfd_arch_mips`, text/data/stack start addresses from `USRTEXT/USRDATA/USRSTACK`; failing signal is extracted via `u.u_arg[0]`.
- Dependencies: `<sys/param.h>`, `<machine/vmparam.h>`, and an in-memory traditional core `u` area layout reachable through `core_bfd->tdata.trad_core_data`.
- Integration role: supplies per-host constants consumed by generic traditional core readers rather than implementing parsing itself.
- Risks: tightly coupled to legacy kernel header names and `struct user` field layout; signal extraction through `u_arg[0]` is non-obvious and ABI-fragile.
- Study notes: this file is almost entirely contract-by-macro; the key thing to verify elsewhere is which generic core backend consumes `HOST_*` and `TRAD_UNIX_CORE_FILE_FAILING_SIGNAL`.
