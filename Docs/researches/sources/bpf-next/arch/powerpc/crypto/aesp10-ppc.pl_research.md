# Research: sources/bpf-next/arch/powerpc/crypto/aesp10-ppc.pl

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/crypto/aesp10-ppc.pl`
Purpose: Perl perlasm generator for POWER8+/PowerISA 2.07 AES code, emitting key setup plus single-block encrypt/decrypt assembly with endian-aware output.

Important symbols/configuration: `$flavour` selects 32/64-bit ABI and LE/BE behavior; `${prefix}` is `aes_p10`; emits `.${prefix}_set_encrypt_key`, `.${prefix}_set_decrypt_key`, `.${prefix}_encrypt`, `.${prefix}_decrypt`. `Lconsts`/`rcon` build embedded round constants. The tail loop rewrites pseudo-ops marked with `?`, `le?`, `be?`, and endian-tagged data (`?rev`, `?inv`, `?asis`).

Dependencies: Requires sibling `ppc-xlate.pl`; assumes assemblers/consumers understand translated VMX/VSX/crypto opcodes; depends on PowerISA vcipher/vsbox instructions and VSX unaligned loads/stores.

Integration role: Source-generation step for the kernel’s PowerPC AES backend; produces ABI-specific assembly while hiding per-endian instruction shims in Perl rather than duplicating `.S` files.

Risks: Complex in-place endian rewriting is easy to break; uses `vrsave` SPR semantics that are later normalized by `ppc-xlate.pl`; alignment handling explicitly trades safety for speed near page boundaries; key schedule writes into partially aligned output using mask/select sequences, so layout assumptions matter.

Study notes: Read in three passes: ABI setup, key-schedule emitters (`Loop128`/`L192`/`L256`), then the final text post-processor that turns pseudo-assembly into concrete source.
