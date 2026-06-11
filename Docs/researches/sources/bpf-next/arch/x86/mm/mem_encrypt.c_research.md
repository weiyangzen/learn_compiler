# Research: sources/bpf-next/arch/x86/mm/mem_encrypt.c

Source group: `group-000949-c05c2368a0db`
Grouped report: `Docs/researches/groups/group-000949-c05c2368a0db_research.md`

## `sources/bpf-next/arch/x86/mm/mem_encrypt.c`
- Purpose: common architecture glue for x86 memory-encryption features, especially DMA-policy selection and boot-time SWIOTLB sizing.
- Important symbols/config: `force_dma_unencrypted()` chooses unencrypted DMA for SEV guests or SME-host cases with limited DMA masks; `mem_encrypt_init()` updates SWIOTLB attributes and prints active feature state; `mem_encrypt_setup_arch()` sizes SWIOTLB as a fraction of guest RAM and installs virtio restricted-memory callbacks.
- Dependencies/integration/risks/study notes: depends on `cc_platform_has()` feature bits, `sme_me_mask`, SWIOTLB, virtio restricted-memory hooks, and SNP prep helpers. Risk is performance sensitivity from SWIOTLB sizing and device DMA-mask interpretation.
