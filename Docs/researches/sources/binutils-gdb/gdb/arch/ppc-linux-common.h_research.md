# Research: sources/binutils-gdb/gdb/arch/ppc-linux-common.h

Source group: `group-000281-e1bda254c644`
Grouped report: `Docs/researches/groups/group-000281-e1bda254c644_research.md`

## `sources/binutils-gdb/gdb/arch/ppc-linux-common.h`
- Purpose: shared PPC/Linux constants for regset sizes plus the small feature struct used to select target descriptions.
- Important symbols: `PPC_LINUX_SIZEOF_*` regset constants, `struct ppc_linux_features`, `ppc_linux_no_features`, and declarations for `ppc_linux_has_isa205` / `ppc_linux_match_description`.
- Dependencies/integration: used by both native/core-note code and tdesc-selection code. The size macros are ABI-relevant because they describe exact note/regset layouts.
- Risks/study notes: the size macros encode multiple kernel/corefile formats and must stay aligned with platform ABIs. `ppc_linux_features` is a simple bag of booleans; any newly relevant capability requires touching both this struct and the selection ladder in `.c`.
