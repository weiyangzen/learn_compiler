# Research: sources/bpf-next/arch/sparc/kernel/vmlinux.lds.S

Source group: `group-000893-ec053a4a6885`
Grouped report: `Docs/researches/groups/group-000893-ec053a4a6885_research.md`

## `sources/bpf-next/arch/sparc/kernel/vmlinux.lds.S`
- Purpose: linker script for sparc32/sparc64 kernel images, fixing absolute early-boot layout and collecting runtime patch sections.
- Important symbols/config: `INITIAL_ADDRESS`, `TEXTSTART`, `swapper_pg_dir`, `jiffies` aliasing, `ASSERT((swapper_tsb == ...))` on sparc64, section blocks for `.sun4v_*`, `.tsb_*_patch`, `.popc_*_patch`, `.sun_m7_*_patch`, and per-CPU/init sections.
- Dependencies/integration: layout assumptions are consumed by early assembly and runtime patchers; exception tables, init sections, percpu placement, and special patch metadata all originate here.
- Risks/study notes: this file is ABI-critical for early boot and self-modifying patch code. The named patch sections are a useful map of all runtime instruction rewriting facilities in this subset.
