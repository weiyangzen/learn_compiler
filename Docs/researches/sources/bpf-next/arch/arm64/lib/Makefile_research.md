# Research: sources/bpf-next/arch/arm64/lib/Makefile

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/lib/Makefile`
Build manifest for arch/arm64 lib routines. It selects the core assembly/C helpers for memory/string/uaccess primitives and conditionally adds MTE, KASAN SW tags, and error injection support via config symbols such as `CONFIG_ARCH_HAS_UACCESS_FLUSHCACHE`, `CONFIG_ARM64_MTE`, and `CONFIG_KASAN_SW_TAGS`. Integration role is purely build wiring; study it to know which low-level routines are always present versus feature-gated.
