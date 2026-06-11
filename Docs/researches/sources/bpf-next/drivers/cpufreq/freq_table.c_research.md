# Research: sources/bpf-next/drivers/cpufreq/freq_table.c

Source group: `group-001216-458dfd6aba60`
Grouped report: `Docs/researches/groups/group-001216-458dfd6aba60_research.md`

## `sources/bpf-next/drivers/cpufreq/freq_table.c`
- Purpose: shared helpers for cpufreq frequency tables: min/max derivation, verification, target lookup, sysfs frequency listing, and sort detection.
- Important symbols: `cpufreq_frequency_table_cpuinfo()`, `cpufreq_frequency_table_verify()`, `cpufreq_generic_frequency_table_verify()`, `cpufreq_table_index_unsorted()`, `cpufreq_frequency_table_get_index()`, `cpufreq_table_validate_and_sort()`.
- Dependencies: cpufreq core helpers/macros and boost state (`cpufreq_boost_enabled()`, `policy->boost_enabled`).
- Integration role: used by many `target_index` drivers and by core initialization to validate and annotate `policy->freq_table`.
- Risks: boost frequencies are conditionally excluded from cpuinfo min/max depending on global/per-policy boost state. Unsorted tables are supported, but lookup semantics differ by relation and duplicate frequencies are rejected.
- Study notes: `cpufreq_table_validate_and_sort()` is the normal bring-up path: derive cpuinfo bounds, mark boost support, and classify sort order for later fast target selection.
