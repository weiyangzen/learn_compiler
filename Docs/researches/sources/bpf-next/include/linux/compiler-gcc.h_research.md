# Research: sources/bpf-next/include/linux/compiler-gcc.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/compiler-gcc.h`
Purpose: GCC-specific compiler feature/attribute normalization corresponding to the Clang header.

- Important symbols: `GCC_VERSION`, `RELOC_HIDE`, `__latent_entropy`, `barrier_before_unreachable()`, sanitizer attributes, diagnostic helpers, `KASAN_ABI_VERSION`, `CC_HAS_TYPEOF_UNQUAL`.
- Configuration: `CONFIG_ARCH_USE_BUILTIN_BSWAP`, `CONFIG_SHADOW_CALL_STACK`, `CONFIG_KCOV`, and sanitizer predefines drive conditional definitions.
- Dependencies: included only via the common compiler layer.
- Integration role: centralizes GCC-version workarounds and feature toggles so generic kernel code does not branch on raw `__GNUC__` everywhere.
- Risks: some macros intentionally paper over GCC optimizer bugs (`RELOC_HIDE`, `barrier_before_unreachable`) or feature misbehavior (`__alloc_size__` removal before GCC 9.1). These are correctness-sensitive, not cosmetic.
- Study notes: unlike Clang, GCC has no KMSAN support here, and coverage/no-sanitize support is more version-gated.
