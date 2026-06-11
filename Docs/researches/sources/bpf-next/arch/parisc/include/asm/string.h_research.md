# Research: sources/bpf-next/arch/parisc/include/asm/string.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/asm/string.h`
Purpose: advertises PA-RISC arch-specific `memset` and `memcpy`.

Important symbols/configuration:
- `__HAVE_ARCH_MEMSET`, `__HAVE_ARCH_MEMCPY`.
- Prototypes for `memset` and `memcpy`.

Dependencies/integration:
- Overrides generic string routines when this arch provides optimized implementations.

Risks/study notes:
- Prototype mismatch here would be user-visible to kernel C code.
- No inline behavior here; implementation lives elsewhere.
