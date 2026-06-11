# Research: sources/bpf-next/arch/mips/vdso/vdso.lds.S

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/vdso/vdso.lds.S`
- Purpose/integration: linker script for MIPS VDSO images across ABIs, defining layout, program headers, exported symbol versions, and discard policy.
- Key symbols/deps: `VDSO_VVAR_SYMS`, explicit output formats per ABI, manual `.mips_abiflags` placement, PT_MIPS_ABIFLAGS/REGINFO phdrs, symbol version block `LINUX_2.6`, and conditional export suppression when `CONFIG_MIPS_DISABLE_VDSO` is set.
- Risks/study notes: relocatable/data/bss sections are discarded aggressively; the script is tailored for a pure shared-object image mapped directly by the kernel.
