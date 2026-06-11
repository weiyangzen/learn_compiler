# Research: sources/bpf-next/arch/x86/include/asm/runtime-const.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/runtime-const.h`
- Runtime text-constant infrastructure for patching pointer/immediate sites at init time. Provides assembler/C emitters, section naming conventions, and fixup helpers.
- Integration role is early text patching before RO text enforcement. Risks: forbidden in modules, relies on special sections and exact instruction encodings, and only supports init-time patching while text is writable and not yet executed.
