# Research: sources/bpf-next/include/linux/bitrev.h

Source group: `group-003745-110178ceac2f`
Grouped report: `Docs/researches/groups/group-003745-110178ceac2f_research.md`

## `sources/bpf-next/include/linux/bitrev.h`
Purpose: bit-reversal helpers for 8/16/32-bit values, with optional architecture overrides and constant-expression macros.

Important symbols/configuration: arch substitution via `CONFIG_HAVE_ARCH_BITREVERSE`, fallback lookup table `byte_rev_table[256]`, runtime helpers `__bitrev8/16/32`, mixed helper `__bitrev8x4(x)` (`swab32` + per-byte reversal), and constant macros `__constant_bitrev{8,16,32,8x4}` used by public `bitrev*()` macros through `__builtin_constant_p`.

Dependencies: `linux/types.h`, possible `asm/bitrev.h`, and an implicit `swab32()` provider from broader include graph.

Integration role: reusable low-level primitive for protocol, CRC, codec, or hardware register code that needs reflected bit ordering while still allowing compile-time folding.

Risks: `__bitrev8x4()` semantics are not “reverse all 32 bits”; it reverses bits within each byte after byte swap, so callers need to choose between `bitrev32()` and `bitrev8x4()` carefully. Table-based fallback depends on external definition of `byte_rev_table`.

Study notes: the public macros are a classic kernel pattern: constant inputs use macro algebra, dynamic inputs call inline/runtime helpers.
