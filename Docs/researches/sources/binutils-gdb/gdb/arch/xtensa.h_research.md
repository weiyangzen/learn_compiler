# Research: sources/binutils-gdb/gdb/arch/xtensa.h

Source group: `group-000281-e1bda254c644`
Grouped report: `Docs/researches/groups/group-000281-e1bda254c644_research.md`

## `sources/binutils-gdb/gdb/arch/xtensa.h`
- Purpose: defines the Xtensa ELF core-file general-register layout as seen in `.reg`.
- Important symbols: `xtensa_elf_greg_t`, `xtensa_elf_gregset_t`, `XTENSA_ELF_NGREG`, and `C0_NREGS`.
- Dependencies/integration: ABI-facing structure copied from target-side ELF headers; used by corefile/register-set code.
- Risks/study notes: the layout is explicit, including many reserved words and `ar[64]`. Any kernel/ELF layout drift would require synchronized updates because this structure fixes field order and count.
