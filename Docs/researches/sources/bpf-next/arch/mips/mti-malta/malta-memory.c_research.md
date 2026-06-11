# Research: sources/bpf-next/arch/mips/mti-malta/malta-memory.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mti-malta/malta-memory.c`
- Purpose: Malta memory-init hooks and EVA-specific free-init-pages adaptation.
- Important symbols/config: global `physical_memsize`; `fw_meminit()` installs `free_init_pages_eva_malta` when `CONFIG_EVA`; `mips_cdmm_phys_base()` returns a fixed “typically unused” address.
- Dependencies/integration: small board-specific add-on to generic firmware memory discovery and EVA handling.
- Risks/study notes: most real memory sizing happens in `malta-dtshim.c`; this file mostly provides Malta-specific hooks.
