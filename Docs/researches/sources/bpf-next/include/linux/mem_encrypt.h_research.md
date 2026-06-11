# Research: sources/bpf-next/include/linux/mem_encrypt.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/mem_encrypt.h`
Provides generic memory-encryption address helpers, mostly for AMD SME/SEV-capable systems. Key symbols are `__sme_set`, `__sme_clr`, and the DMA address conversion helpers `dma_addr_encrypted`, `dma_addr_unencrypted`, and `dma_addr_canonical`, with architecture hooks only when `CONFIG_ARCH_HAS_MEM_ENCRYPT` is enabled.
Integration role is cross-arch MM/DMA glue. Main study point is that the helpers collapse to no-ops without config support, so callers must treat them as semantic markers rather than proof that encryption is active.
