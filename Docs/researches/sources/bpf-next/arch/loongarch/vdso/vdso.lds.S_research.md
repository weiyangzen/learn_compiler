# Research: sources/bpf-next/arch/loongarch/vdso/vdso.lds.S

Source group: `group-000752-940ba435c1c4`
Grouped report: `Docs/researches/groups/group-000752-940ba435c1c4_research.md`

## `sources/bpf-next/arch/loongarch/vdso/vdso.lds.S`
- Purpose: linker script defining the LoongArch vDSO ELF layout, exported ABI, and program headers.
- Important symbols/config: places hash/version/note/text/eh-frame/dynamic/rodata sections; defines `PHDRS`; exports version block `LINUX_5.10`; conditionally exports time symbols under `CONFIG_GENERIC_GETTIMEOFDAY`; sets `VDSO_sigreturn = __vdso_rt_sigreturn`.
- Dependencies: `asm/page.h`, generated offsets, and `vdso/datapage.h` for `VDSO_VVAR_SYMS`.
- Integration role: central ABI contract for which vDSO symbols exist, where they live, and how the kernel can find VVAR and sigreturn pieces.
- Risks/study notes: symbol list drift is high impact because userspace and kernel both depend on exact names/versions; `/DISCARD/` removes writable/data sections, so vDSO code must remain effectively read-only and self-contained.
