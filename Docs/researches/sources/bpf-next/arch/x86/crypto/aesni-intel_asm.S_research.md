# Research: sources/bpf-next/arch/x86/crypto/aesni-intel_asm.S

Source group: `group-000903-59df2e3c82ea`
Grouped report: `Docs/researches/groups/group-000903-59df2e3c82ea_research.md`

## `sources/bpf-next/arch/x86/crypto/aesni-intel_asm.S`
- Purpose: older foundational AES-NI assembly implementing key expansion plus ECB/CBC/CTS-CBC/CTR/XTS mode primitives; supports both x86_64 and 32-bit x86 in one file, with some x86_64-only pieces such as CTR.
- Important symbols/config: key expansion helpers `_key_expansion_{128,192a,192b,256a,256b}`, single-/four-block cores `_aesni_{enc,dec}{1,4}`, mode entry points like `aesni_ecb_enc`, `aesni_cbc_dec`, `aesni_ctr_enc`, `aesni_xts_{enc,dec}`. The key schedule stores encryption round keys at the base, decryption round keys at `+240`, and key length at offset `480`.
- Dependencies/integration: includes `<linux/linkage.h>`, `<linux/objtool.h>`, `<asm/frame.h>`. These routines are the low-level targets called by `aesni-intel_glue.c`, which provides crypto API registration and FPU-context handling.
- Implementation role: this is the baseline AES-NI backend and the non-VAES fallback. It exposes reusable internal ABIs (`_aesni_enc1`, `_aesni_enc4`, etc.) so the public mode functions can compose around them with minimal duplication.
- Risks/study notes: hardcoded struct offsets are a major ABI dependency. CBC-CTS and XTS tail handling rely on shuffle-table byte rearrangements and are easy to break if refactored mechanically. The 32-bit/64-bit dual support increases macro/register complexity and makes control-flow auditing harder than in the newer VAES-only files.
