# Research: sources/bpf-next/arch/s390/kernel/vdso/vdso.lds.S

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/vdso/vdso.lds.S`
- Linker script for the s390 vDSO ELF shared object.
- Defines one RX PT_LOAD text segment plus note/dynamic/eh-frame headers, exports only `__kernel_*` API symbols under `VDSO_VERSION_STRING`, and discards writable sections.
- Places `.altinstructions`/`.altinstr_replacement` inside the text image so runtime alternative patching can operate on the vDSO.
- Includes VVAR symbols via `VDSO_VVAR_SYMS` and aligns/exports `_end`/`etext` as usual.
- Risks/study notes: linker script is central to vDSO ABI/layout; exported symbols and program-header layout must match runtime mapping and userspace expectations.
