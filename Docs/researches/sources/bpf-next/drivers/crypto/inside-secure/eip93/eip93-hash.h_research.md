# Research: sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-hash.h

Source group: `group-001237-d7fd4e9b8c75`
Grouped report: `Docs/researches/groups/group-001237-d7fd4e9b8c75_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-hash.h`
Purpose: shared structs and externs for EIP93 hash/HMAC code.  
Important symbols/configuration: `struct eip93_hash_ctx` stores device flags plus precomputed `ipad/opad`; `struct eip93_hash_reqctx` embeds DMA-aligned SA records/state and a 64-byte staging buffer; `struct eip93_hash_export_state` is the import/export ABI.  
Dependencies: `sha2.h` for block sizes, plus local core/register headers.  
Integration role: defines the memory layout that `eip93-hash.c` depends on for DMA-safe hashing and state serialization.  
Risks/study notes: comments emphasize DMA alignment and 64-byte block accumulation; this structure layout is effectively hardware-facing ABI.
