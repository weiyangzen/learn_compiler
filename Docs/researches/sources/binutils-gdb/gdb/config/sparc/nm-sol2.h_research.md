# Research: sources/binutils-gdb/gdb/config/sparc/nm-sol2.h

Source group: `group-000291-debb4a167d91`
Grouped report: `Docs/researches/groups/group-000291-debb4a167d91_research.md`

## `sources/binutils-gdb/gdb/config/sparc/nm-sol2.h`
Purpose: Solaris/SPARC native-target register-set type mapping.

Important symbols/configuration:
- `GDB_GREGSET_T` -> `prgregset_t`
- `GDB_FPREGSET_T` -> `prfpregset_t`

Dependencies and integration:
- Assumes Solaris procfs register-set typedefs.
- Used by SPARC Solaris native debugging code needing abstract register-set names.

Integration role:
- Another target-specific alias layer, analogous to `nm-linux.h` but for Solaris procfs ABI types.

Risks:
- Entirely dependent on Solaris header/type availability and exact procfs ABI definitions.

Study notes:
- Compare with `nm-linux.h`: same abstraction goal, different host ABI backing types.
