# Research: sources/bpf-next/lib/crypto/arm/poly1305-armv4.pl

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crypto/arm/poly1305-armv4.pl`
PerlAsm generator for ARM Poly1305 code, emitting scalar ARMv4-compatible routines plus optional NEON acceleration tables and blocks code when `__ARM_MAX_ARCH__>=7`. Important generated entry points are `poly1305_init`, `poly1305_blocks`, `poly1305_emit`, and the NEON helpers `poly1305_init_neon` / `poly1305_blocks_neon`; it also embeds substantial commentary about radix conversions, lazy reduction bounds, and CPU performance tradeoffs. Dependencies include the `arm-xlate.pl` translator, kernel/non-kernel preprocessor branches, and the specific `poly1305_block_state` layout expected by the emitted assembly. Risk is generator complexity: changes should be made at the Perl level, and correctness depends on both the code generator logic and the translated assembly flavor.
