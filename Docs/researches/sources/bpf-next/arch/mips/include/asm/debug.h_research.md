# Research: sources/bpf-next/arch/mips/include/asm/debug.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/debug.h`
- Purpose: declares the top-level MIPS DebugFS directory anchor.
- Important symbols/config: `extern struct dentry *mips_debugfs_dir`.
- Dependencies/integration/risk: depends on `linux/dcache.h`; any MIPS-specific debugfs producer should place entries below this node. Minimal surface; lifetime/creation is elsewhere.
