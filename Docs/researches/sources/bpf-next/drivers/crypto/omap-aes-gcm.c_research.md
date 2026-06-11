# Research: sources/bpf-next/drivers/crypto/omap-aes-gcm.c

Source group: `group-001247-97dc83ad0177`
Grouped report: `Docs/researches/groups/group-001247-97dc83ad0177_research.md`

## `sources/bpf-next/drivers/crypto/omap-aes-gcm.c`
Purpose: OMAP AES GCM/RFC4106 AEAD implementation layered on the OMAP AES engine/DMA infrastructure. Important symbols: queue/finish helpers, `omap_aes_gcm_copy_buffers()` aligning AAD and payload into separate SG regions, software `do_encrypt_iv()` precomputing `E(K, J0)`, DMA completion callback XORing hardware tag output into request context, and public AEAD entry points/setters. Dependencies/integration: relies on shared device/request structures from `omap-crypto.h`/`omap-aes.h`, the crypto engine framework, DMA helpers from `omap-aes.c`, and software AES key schedule for the precomputed tag mask. Risks/study notes: decrypt authenticates by checking whether the accumulated per-byte tag buffer becomes zero after XORing received and computed tags; RFC4106 subtracts 8 bytes from associated-data length; buffer alignment/copy flags determine whether temporary SG storage is used.
