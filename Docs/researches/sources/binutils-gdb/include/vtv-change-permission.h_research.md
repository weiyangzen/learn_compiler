# Research: sources/binutils-gdb/include/vtv-change-permission.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vtv-change-permission.h`
- Purpose: GCC support header for changing permissions on VTV-related memory, likely vtable verification tables.
- Important symbols: permission mode constants `__VLTP_READ_ONLY` and `__VLTP_READ_WRITE`; function declaration `__VLTChangePermission(int)`; platform-selected `VTV_PAGE_SIZE`.
- Dependencies: only conditional preprocessor environment (`BIG_PAGE_SIZE`, Solaris SPARC, `__loongarch_lp64`, C++).
- Integration role: this is a narrow ABI contract between generated/runtime code and a permission-changing implementation.
- Risks/study notes: page-size selection is compile-time and incomplete; LoongArch comment explicitly says only default 16 KiB is supported, so runtime mismatch is a real hazard.
