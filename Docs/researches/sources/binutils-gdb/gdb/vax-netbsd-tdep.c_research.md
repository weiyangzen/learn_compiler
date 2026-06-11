# Research: sources/binutils-gdb/gdb/vax-netbsd-tdep.c

Source group: `group-000402-ecbd967ea8dc`
Grouped report: `Docs/researches/groups/group-000402-ecbd967ea8dc_research.md`

## `sources/binutils-gdb/gdb/vax-netbsd-tdep.c`
- Purpose: OS ABI glue for NetBSD/VAX ELF.
- Main logic: `vaxnbsd_elf_init_abi` first applies generic NetBSD ABI setup with `nbsd_init_abi`, then installs SVR4 shared-library operations through `set_solib_svr4_ops(..., make_svr4_ilp32_solib_ops)`.
- Dependencies: `osabi.h`, `arch-utils.h`, generic NetBSD target code, VAX target definitions, and SVR4 solib handling.
- Integration role: `INIT_GDB_FILE(vaxnbsd_tdep)` registers the initializer for `(bfd_arch_vax, GDB_OSABI_NETBSD)`, so `vax_gdbarch_init` can apply these overrides through `gdbarch_init_osabi`.
- Risks: minimal file, but behavior depends entirely on external ABI hooks; if NetBSD/VAX diverges from generic ILP32 SVR4 shared library assumptions, this is where the mismatch enters.
- Study notes: read together with `vax-tdep.c` to separate generic VAX mechanics from NetBSD-specific ELF/solib policy.
