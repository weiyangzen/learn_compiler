# Research: sources/bpf-next/arch/loongarch/vdso/vdso.S

Source group: `group-000752-940ba435c1c4`
Grouped report: `Docs/researches/groups/group-000752-940ba435c1c4_research.md`

## `sources/bpf-next/arch/loongarch/vdso/vdso.S`
- Purpose: embeds the built LoongArch vDSO shared object into the kernel image.
- Important symbols/config: page-aligned `vdso_start`/`vdso_end`; `.incbin "arch/loongarch/vdso/vdso.so"` pulls in the final binary blob verbatim.
- Dependencies: `asm/page.h` for `PAGE_SIZE`, `linux/init.h`/`linux/linkage.h` for section/linkage helpers, and the prior build step that produces `vdso.so`.
- Integration role: this is the bridge between the standalone vDSO ELF and the in-kernel image that maps it into userspace.
- Risks/study notes: build-path coupling is strict; page padding affects image size and alignment but is required for mapping boundaries.
