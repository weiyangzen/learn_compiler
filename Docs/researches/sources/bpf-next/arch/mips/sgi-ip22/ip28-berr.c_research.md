# Research: sources/bpf-next/arch/mips/sgi-ip22/ip28-berr.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip22/ip28-berr.c`
- Purpose: enhanced IP28 bus-error diagnosis that tries to distinguish fatal hardware faults from speculative or DMA-induced asynchronous errors.
- Key symbols: counters `count_be_*`, `debug_be_interrupt`, large state snapshots (`hpc3`, `cache_tags`), `save_cache_tags()`, `print_cache_tags()`, `ip28_be_interrupt()`, `ip28_be_handler()`, `ip28_show_be_info()`, `debug_be_setup()`.
- Dependencies/integration: deeply tied to SGIMC/HPC3/IP28 cache layout, installed via `ip22_be_init()`, and optionally enabled for extra logging with the `ip28_debug_be` boot parameter.
- Risks/study notes: the recovery heuristics are complex and hardware-specific. This is one of the most diagnosis-heavy files in the subset; tracing why a fault becomes `MIPS_BE_DISCARD` vs `MIPS_BE_FATAL` is a good study target.
