# Research: sources/bpf-next/lib/crypto/x86/aes.h

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/x86/aes.h`
- Purpose: x86 arch-dispatch layer selecting AES-NI or generic AES implementations for key expansion and block operations.
- Important symbols/config: static key `have_aes`; wrappers `aes_preparekey_arch`, `aes_encrypt_arch`, `aes_decrypt_arch`, and init hook `aes_mod_init_arch`.
- Dependencies: `<asm/fpu/api.h>`, CPU feature test `X86_FEATURE_AES`, `irq_fpu_usable()`, `kernel_fpu_begin/end()`, generic AES helpers and key structs/types from surrounding code.
- Integration role: bridges generic lib/crypto AES code to the assembly routines in `aes-aesni.S`, while preserving a generic fallback and compatible expanded-key format.
- Risks/study notes: dispatch is gated both by CPU feature and FPU usability; callers in atomic/irq-hostile contexts may still take generic code even on AES-capable CPUs. AES-192 always falls back to generic expansion.
