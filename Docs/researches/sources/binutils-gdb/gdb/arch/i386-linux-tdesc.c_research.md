# Research: sources/binutils-gdb/gdb/arch/i386-linux-tdesc.c

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/i386-linux-tdesc.c`
- Purpose: GNU/Linux i386 target-description cache keyed by normalized `xstate_bv`.
- Important symbols: `i386_linux_read_description`, static `i386_tdesc_cache`, `x86_linux_i386_xstate_bv_feature_mask`, `x86_linux_post_init_tdesc`.
- Dependencies/integration: wraps generic `i386_create_target_description` with Linux-specific post-init and caching.
- Risks: same cache-key normalization caveat as AMD64; incorrect masking would conflate distinct feature sets.
- Study notes: structurally parallel to `amd64-linux-tdesc.c`, but without x32 split.
