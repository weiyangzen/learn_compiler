# Research: sources/binutils-gdb/gold/aarch64-reloc.def

Source group: `group-000428-b527c3947598`
Grouped report: `Docs/researches/groups/group-000428-b527c3947598_research.md`

## `sources/binutils-gdb/gold/aarch64-reloc.def`
Purpose: declarative relocation database for AArch64 gold support. Each `ARD(...)` line encodes relocation name, type/class, implementation status, grouping, range/alignment checks, extracted bit slice, symbol reference flags, and associated instruction kind.

Important symbols/configuration: macro rows such as `ARD(ABS64, ...)`, `ARD(CALL26, ...)`, TLS families, and local alignment helpers `RL_CHECK_ALIGN2/4/8/16`. Comments map groups to ELF ABI tables and explain the overloaded `(L,U)` checking convention used by `rvalue_checkup`.

Dependencies/integration: included by `aarch64-reloc-property.cc` under a locally defined `ARD` macro. It is effectively a data source for generating the relocation property table at compile time.

Risks: correctness depends entirely on the consistency of these encoded parameters; a wrong range, bit slice, or reference flag silently misclassifies relocations. Formatting is compact and hard to audit without the constructor macro in view.

Study notes: this file is the authoritative relocation inventory in this subset. Read rows together with the constructor macro in `aarch64-reloc-property.cc` to decode each column’s meaning.
