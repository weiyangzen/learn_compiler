# Research: sources/binutils-gdb/gdb/arch/amd64-linux-tdesc.c

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/amd64-linux-tdesc.c`
- Purpose: GNU/Linux x86-64 target-description cache keyed by filtered `xstate_bv` and x32 mode.
- Important symbols: `amd64_linux_read_description`, per-mode static caches, feature-mask normalization, `x86_linux_post_init_tdesc`.
- Dependencies/integration: depends on generic AMD64 builder and x86 Linux feature-mask helpers; returns borrowed `target_desc *` from static cache storage.
- Risks: cache correctness depends on masking away only irrelevant bits; any missed relevant bit causes descriptor aliasing.
- Study notes: this is a thin cache/post-init layer over `amd64_create_target_description`.
