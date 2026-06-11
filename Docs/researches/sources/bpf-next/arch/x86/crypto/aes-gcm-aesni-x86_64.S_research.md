# Research: sources/bpf-next/arch/x86/crypto/aes-gcm-aesni-x86_64.S

Source group: `group-000902-6c4431f823ac`
Grouped report: `Docs/researches/groups/group-000902-6c4431f823ac_research.md`

## `sources/bpf-next/arch/x86/crypto/aes-gcm-aesni-x86_64.S`
Purpose: AES-GCM implementation for x86_64 targeting AES-NI/PCLMULQDQ, with both SSE-style and AVX-encoded variants generated from the same macros.

Important symbols/configuration: precompute/update/final symbol families for both suffixes (`*_aesni`, `*_aesni_avx`), offsets into `struct aes_gcm_key_aesni`, GHASH multiplication/reduction macros (`_ghash_mul*`, `_ghash_reduce`), 8-block interleaved AES+GHASH update loops, and final constant-time tag verification path for decryption.

Dependencies: AES-NI, PCLMULQDQ, SSE4.1 or AVX, Linux linkage, and the key-struct layout defined elsewhere in the AES-GCM glue/backend.

Integration role: performance-critical authenticated-encryption backend used by the x86 AES-NI crypto module for GCM mode.

Risks: correctness depends on exact struct offsets, byte-reflection conventions for GHASH, and careful handling of partial final blocks. The decryption finalizer masks comparison to `taglen` bytes and must remain constant-time.

Study notes: this file is heavily commented and explains design tradeoffs well. Read `aes_gcm_precompute_*` for key-setup format, then `aes_gcm_{enc,dec}_update_*` for the main pipeline, then `aes_gcm_*_final_*` for tag handling.
