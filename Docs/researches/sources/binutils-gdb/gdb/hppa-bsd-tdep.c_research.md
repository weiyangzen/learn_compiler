# Research: sources/binutils-gdb/gdb/hppa-bsd-tdep.c

Source group: `group-000316-3771bd278eed`
Grouped report: `Docs/researches/groups/group-000316-3771bd278eed_research.md`

## `sources/binutils-gdb/gdb/hppa-bsd-tdep.c`
- Purpose: shared BSD-specific HPPA ABI layer for OpenBSD/NetBSD, mainly for global-pointer recovery, DWARF register init rules, shared-library behavior, and long-double ABI overrides.
- Important symbols: `hppabsd_find_global_pointer` resolves GP from plabels or ELF `.dynamic` `DT_PLTGOT`; `hppabsd_dwarf2_frame_init_reg` maps `PCOQ_HEAD` to return-address semantics and `SP` to CFA.
- ABI/configuration: forces 64-bit `long double` with IEEE double format, marks the target as ELF, installs SVR4 shared-library ops, and delegates trampoline skipping to generic HPPA helpers.
- Dependencies/integration: depends on `hppa-tdep` hooks (`find_global_pointer`, `hppa_in_solib_call_trampoline`, `hppa_skip_trampoline_code`), `solib-svr4`, ELF dynamic tags, and DWARF2 frame setup.
- Risks: GP discovery returns `0` for unresolved PLT entries, so inferior calls/trampoline handling may lack GP in that state; code assumes `.dynamic` scan shape and 32-bit dynamic entries.
- Study notes: this file is a thin OS-family overlay, not a full backend; per-OS files layer additional unwind/core/native logic on top of `hppabsd_init_abi`.
