# Research: sources/bpf-next/include/crypto/acompress.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/acompress.h`
Purpose: public async compression/decompression API, including request layout, allocation helpers, and source/destination mode flags. Key symbols/config: `struct acomp_req`, `struct crypto_acomp`, request flags for SG vs virtual and DMA vs non-DMA, stack/clone macros, request alloc/free helpers, parameter setters including folio-backed convenience wrappers, and `crypto_acomp_{compress,decompress}()`. Dependencies/integration: builds on the generic async crypto request model, scatterlists, folios, and core crypto transform allocation. Risks/study notes: private flags are preserved through callback setup, request ownership can be on-stack or heap, and algorithms must interpret the SG/virt/NONDMA combinations correctly.
