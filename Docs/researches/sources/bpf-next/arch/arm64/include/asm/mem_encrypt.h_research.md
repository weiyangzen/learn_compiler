# Research: sources/bpf-next/arch/arm64/include/asm/mem_encrypt.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/mem_encrypt.h`
- Purpose: arm64 memory-encryption interface, currently framed around Arm CCA Realm behavior and DMA address translation.
- Key symbols/config: `struct arm64_mem_crypt_ops`, registration via `arm64_mem_crypt_ops_register()`, page-state helpers `set_memory_{encrypted,decrypted}()`, `force_dma_unencrypted()` using `is_realm_world()`, and DMA address transforms via `PROT_NS_SHARED`.
- Integration/risk/study: depends on `rsi.h`; this is an arch hook layer, and the main study point is that “encrypted” DMA buffers are represented by non-canonical/shared IPA manipulation rather than a separate software address space.
