# Research: sources/bpf-next/arch/x86/include/asm/vdso.h

Source group: `group-000919-b1028af220c3`
Grouped report: `Docs/researches/groups/group-000919-b1028af220c3_research.md`

## `sources/bpf-next/arch/x86/include/asm/vdso.h`
Purpose: declares the x86 vDSO image descriptor and the core setup/mapping/fault-fixup entry points. Important symbols: `struct vdso_image` with image bytes, size, altinstr/extable metadata, and resolved symbol offsets for sigreturn/vsyscall landing points; exported images `vdso64_image`, `vdsox32_image`, and `vdso32_image`; functions `init_vdso_image()`, `map_vdso_once()`, and `fixup_vdso_exception()`. Dependencies: `asm/page_types.h`, `linux/linkage.h`, `linux/init.h`, and `linux/mm_types.h`; exception fixup takes `struct pt_regs`. Integration role: this is the contract between x86 arch setup, mm mapping code, and the built vDSO blobs. Risks: symbol offsets are stored as `long` and are meaningful only relative to the corresponding image; callers must respect `size` being page-multiple and use the correct image for ABI mode.
