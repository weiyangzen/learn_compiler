# Research: sources/bpf-next/arch/arm64/kernel/image.h

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/image.h`
Purpose: linker-script macros for generating the little-endian arm64 `Image` header fields regardless of kernel endianness or PIE/KASLR mode. Important symbols/macros are `DATA_LE32`, `DEFINE_IMAGE_LE64`, `__HEAD_FLAG_*`, and `HEAD_SYMBOLS`. Dependencies are `asm/image.h` constants and linker-script expression evaluation. Integration role: it feeds header fields consumed by bootloaders and tools such as `kexec_image.c`. Risks are mostly ABI-related: incorrect endian-swapping or flag layout would make images unbootable or misdescribed. Study notes: note the split into hi/lo 32-bit words to avoid problematic ABS64 relocations under PIE.
