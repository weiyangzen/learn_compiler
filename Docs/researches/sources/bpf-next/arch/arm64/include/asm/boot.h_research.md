# Research: sources/bpf-next/arch/arm64/include/asm/boot.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/boot.h`
Purpose: boot protocol alignment/size constants for DTB and kernel image placement. Key symbols: `MIN_FDT_ALIGN`, `MAX_FDT_SIZE`, `MIN_KIMG_ALIGN`. Depends on `linux/sizes.h`; integrates with boot loaders, EFI stub logic, and fixmap FDT mapping. Risks/study: these constants are protocol constraints, so consumers must not silently diverge.
