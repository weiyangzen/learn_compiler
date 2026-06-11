# Research: sources/bpf-next/arch/arm64/include/asm/image.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/image.h`
Purpose: arm64 kernel image header format and flag decoding helpers. Key symbols: `ARM64_IMAGE_MAGIC`, flag shifts/masks, `struct arm64_image_header`, `arm64_image_flag_field()`. Depends on little-endian fixed-width types; integrates with boot loaders and EFI stub image parsing. Risks/study: header fields are protocol data structures, so layout must stay exact.
