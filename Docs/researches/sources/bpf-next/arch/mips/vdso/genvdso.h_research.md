# Research: sources/bpf-next/arch/mips/vdso/genvdso.h

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/vdso/genvdso.h`
- Purpose/integration: templated ELF32/ELF64 helpers used twice by `genvdso.c` to patch section headers and extract symbol offsets.
- Key symbols/deps: `patch_vdso()` renames `.mips_abiflags` to `.MIPS.abiflags`, assigns `SHT_MIPS_ABIFLAGS`, and rejects relocation sections; `get_symbols()` locates `SHT_SYMTAB`, determines ABI from class/flags, and prints required offsets into the generated C struct.
- Study notes: section walking is done generically through `ELF_BITS` macro expansion; there is no relocation processing by design.
