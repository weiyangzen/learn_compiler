# Research: sources/binutils-gdb/ld/emulparams/elf32ppc.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32ppc.sh`
Purpose: Full 32-bit PowerPC ELF emulation atop common PPC logic. Key config: sources `elf32ppccommon.sh` and `plt_unwind.sh`, uses special duplicate `.got`/`.plt`, adds `.glink`, `.rela.branch_lt`, extra relro section, `EXTRA_EM_FILE=ppc32elf`, and optional SPE-handle data-start logic if SPU emulation is present. Dependencies/integration: main PPC32 ELF entry. Risks/study: comments note “magic” `.got`/`.plt` selection in backend code; layout is tightly coupled to PPC emulation implementation.
