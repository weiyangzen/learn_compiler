# Research: sources/bpf-next/arch/x86/crypto/aegis128-aesni-asm.S

Source group: `group-000902-6c4431f823ac`
Grouped report: `Docs/researches/groups/group-000902-6c4431f823ac_research.md`

## `sources/bpf-next/arch/x86/crypto/aegis128-aesni-asm.S`
Purpose: hand-written AES-NI/SSE4.1 implementation of the AEGIS-128 AEAD core.

Important symbols/configuration: exported entry points `aegis128_aesni_init`, `_ad`, `_enc`, `_dec`, `_enc_tail`, `_dec_tail`, and `_final`; macroized state update `aegis128_update`; partial block load/store helpers for tails; constants `.Laegis128_const_{0,1}` and `.Lzeropad_mask`.

Dependencies: AESENC instruction set, Linux linkage macros, and the state/key layout expected by the glue C file.

Integration role: performance-critical primitive implementation used by `aegis128-aesni-glue.c` inside kernel FPU sections.

Risks: tail handling depends on careful overlapping scalar loads/stores and zero-padding. State rotation is manually encoded in multiple fast paths, so any layout mismatch with the C structs would corrupt authentication.

Study notes: the functions operate on five 128-bit state blocks. `*_tail` paths are especially worth studying because they combine partial block I/O with state update and masking.
