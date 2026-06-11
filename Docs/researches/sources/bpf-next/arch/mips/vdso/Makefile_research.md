# Research: sources/bpf-next/arch/mips/vdso/Makefile

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/vdso/Makefile`
- Purpose/integration: full MIPS VDSO build recipe for native, O32, and N32 ABIs, including raw `.so` generation, validation, and conversion into C image blobs.
- Key symbols/deps: `obj-vdso-y`, `ccflags-vdso`/`cflags-vdso`, multi-ABI object rules, `cmd_vdso_mips_check` rejecting PIC `jalr t9`, `genvdso` hostprog, and `CONFIG_MIPS_DISABLE_VDSO` filtering out `vgettimeofday.o`.
- Risks/study notes: the build is intentionally strict: no jump tables, no stack protector, explicit-relocs if available, and post-link disassembly checks for unsupported call sequences.
