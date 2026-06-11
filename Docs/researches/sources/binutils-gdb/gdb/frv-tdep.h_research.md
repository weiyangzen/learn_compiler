# Research: sources/binutils-gdb/gdb/frv-tdep.h

Source group: `group-000308-9a83e6627b30`
Grouped report: `Docs/researches/groups/group-000308-9a83e6627b30_research.md`

## `sources/binutils-gdb/gdb/frv-tdep.h`
- Purpose: FR-V target declarations shared across the backend and related FDPIC/solib code.
- Important symbols/configuration: `enum frv_abi` distinguishes `FRV_ABI_EABI` vs `FRV_ABI_FDPIC`. The large register-number enum defines the ABI-visible register ordering, including pseudo-registers `iacc0` and `accg0..7`; comments warn this ordering affects the remote protocol.
- Dependencies: exposes `CORE_ADDR`, `gdbarch`, and `objfile`-related interfaces without implementation.
- Integration role: provides the public hooks used by `frv-tdep.c` and likely FR-V FDPIC/solib support: `frv_abi`, `frv_fdpic_loadmap_addresses`, `frv_fdpic_find_global_pointer`, `frv_fdpic_find_canonical_descriptor`, and `frv_fetch_objfile_link_map`.
- Risks: changing register numbers is ABI/protocol-sensitive; pseudo-register numbering depends on `frv_num_regs`, so any insertion shifts downstream values.
- Study notes: use this header as the canonical map for FR-V regnums before reading the C implementation.
