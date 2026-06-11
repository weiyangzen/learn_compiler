# Research: sources/binutils-gdb/gdb/arm-fbsd-tdep.h

Source group: `group-000281-e1bda254c644`
Grouped report: `Docs/researches/groups/group-000281-e1bda254c644_research.md`

## `sources/binutils-gdb/gdb/arm-fbsd-tdep.h`
- Purpose: shared constants and declarations for FreeBSD/ARM target support.
- Important symbols: `ARM_FBSD_SIZEOF_*` regset constants, `HWCAP_*` bit definitions, `arm_fbsd_{g,vfp,tls}regset`, and the two overloads of `arm_fbsd_read_description_auxv`.
- Dependencies/integration: supports both native and corefile paths in the matching `.c` files.
- Risks/study notes: the HWCAP constants and regset sizes are ABI facts; wrong values would mis-detect features or mis-parse notes. The overload split separates “current inferior” lookup from explicit auxv/target-driven lookup.
