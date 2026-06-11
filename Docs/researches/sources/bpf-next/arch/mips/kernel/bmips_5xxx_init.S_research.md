# Research: sources/bpf-next/arch/mips/kernel/bmips_5xxx_init.S

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/bmips_5xxx_init.S`
- Purpose: low-level BMIPS5000 secondary-core initialization, especially cache and Broadcom-specific CP0 setup.
- Important symbols: cache sizing routines `size_i_cache`/`size_d_cache`, `enable_ID`, `l1_init`, `set_branch_pred`, `set_luc`, `set_cwf_tse`, `set_clock_ratio`, `set_zephyr`, `set_llmb`, `core_init`, `clear_jump_target_buffer`, `bmips_5xxx_init`.
- Dependencies/integration: tied to Broadcom BMIPS CP0 extensions and cache op semantics; used from BMIPS reset/SMP vectors.
- Risks/study notes: heavy use of raw CP0 encodings and magic constants; this is silicon-specific bringup code where wrong sequencing can be fatal very early.
