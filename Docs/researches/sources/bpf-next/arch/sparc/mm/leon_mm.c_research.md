# Research: sources/bpf-next/arch/sparc/mm/leon_mm.c

Source group: `group-000895-46624281c99c`
Grouped report: `Docs/researches/groups/group-000895-46624281c99c_research.md`

## `sources/bpf-next/arch/sparc/mm/leon_mm.c`
LEON-specific sparc32 MMU/cache/TLB backend with a software SRMMU probe. `leon_swprobe()` walks context/page tables through LEON bypass loads, cache/TLB routines flush via LEON ASIs, `leon_flush_needed()` inspects cache geometry to decide whether to flush on context switch, and `init_leon()` installs a `sparc32_cachetlb_ops` table plus `poke_srmmu`.

Dependencies are LEON ASIs/register layouts and generic sparc32 MM hooks from `mm_32.h`. Risks are hardware specificity, manual page-table walking in physical space, and the policy decision that cache flushes may be skipped depending on cache associativity/set size.
