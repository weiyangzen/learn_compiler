# Research: sources/bpf-next/arch/mips/include/asm/wbflush.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/wbflush.h`
- Write-buffer flush abstraction.
- If `CONFIG_CPU_HAS_WB`, `wbflush()` becomes `__sync(); __wbflush();`; otherwise it falls back to `fast_iob()`. Setup is via `wbflush_setup()`.
- Study note: ordering semantics are explicit; this is one of the few places combining compiler/CPU barrier and platform-specific flush callback.
