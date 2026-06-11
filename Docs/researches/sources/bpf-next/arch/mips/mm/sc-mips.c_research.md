# Research: sources/bpf-next/arch/mips/mm/sc-mips.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mm/sc-mips.c`
- Purpose: generic MIPS32/MIPS64 L2 cache backend, including CM/GCR prefetch support.
- Important symbols/config: `mips_sc_wback_inv()`/`mips_sc_inv()` call `blast_*scache_range`; prefetch is controlled via CM 2.5+ GCR registers in `mips_sc_prefetch_enable/disable/is_enabled`; `mips_sc_is_activated()`, `mips_sc_probe_cm3()`, and `mips_sc_probe()` derive cache geometry from CP0 config or GCR config, with XBurst machine-specific overrides.
- Dependencies/integration: populates `current_cpu_data.scache`, sets `MIPS_CPU_INCLUSIVE_CACHES`, installs `mips_sc_ops` into `bcops`.
- Risks/study notes: much of the probing trusts implementation-defined `config2` fields and platform conventions; the comment already calls out that this should ideally become platform-specific.
