# Research: sources/bpf-next/arch/alpha/include/asm/cache.h

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/include/asm/cache.h`
- Purpose: Alpha cache-line geometry definitions.
- Important symbols/config: `L1_CACHE_BYTES`/`SHIFT` are `64/6` for `CONFIG_ALPHA_GENERIC || CONFIG_ALPHA_EV6`, else `32/5`; `SMP_CACHE_BYTES = L1_CACHE_BYTES`.
- Dependencies: selected CPU configuration.
- Integration role: feeds generic alignment/cacheline-sensitive kernel code and slab/percpu layout.
- Risks: cacheline size is ABI-adjacent for structure alignment/padding decisions; generic build vs specific CPU selection changes this.
- Study notes: tiny header, but it reflects the per-CPU-generation tuning chosen earlier in Alpha Kconfig/Makefile.
