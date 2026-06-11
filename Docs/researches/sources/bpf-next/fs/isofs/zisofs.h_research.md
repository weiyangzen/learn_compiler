# Research: sources/bpf-next/fs/isofs/zisofs.h

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/isofs/zisofs.h`
Purpose: tiny feature-gated header for zisofs integration points. Important symbols/configuration: under `CONFIG_ZISOFS`, exports `zisofs_aops`, `zisofs_init()`, `zisofs_cleanup()`. Dependencies/integration: lets `inode.c` select decompression address-space ops only when built. Risks/study notes: no fallback declarations outside the config guard, so callers must be equally compile-gated.
