# Research: sources/bpf-next/arch/arm64/include/asm/hwcap.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/hwcap.h`
Purpose: userspace HWCAP bit definitions plus kernel-internal HWCAP numbering bridge. Key symbols: `COMPAT_HWCAP*`, `__khwcap_feature*`, included `asm/kernel-hwcap.h`, `ELF_HWCAP{,2,3}` macros. Depends on UAPI hwcap values and cpufeature-provided `cpu_get_elf_hwcap*`; integrates with ELF auxvec and kernel feature bitmaps. Risks/study: kernel HWCAP numbering is a dense internal namespace, not the raw userspace bit positions.
