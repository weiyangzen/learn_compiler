# Research: sources/bpf-next/tools/perf/util/amd-sample-raw.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/util/amd-sample-raw.c`
Purpose: AMD IBS raw-sample decoder for `perf script/report -D` style raw output.

Important symbols/configuration: global CPU/PMU capability state (`cpu_family`, `ibs_fetch_type`, `zen4_ibs_extensions`, etc.), printers `pr_ibs_*`, sample validators, `evlist__amd_sample_raw()`, `parse_cpuid()`, and `evlist__has_amd_ibs()`. It decodes multiple IBS MSR layouts and applies erratum-specific workarounds.

Dependencies/integration: depends on AMD IBS register unions from `arch/x86/include/asm/amd/ibs.h`, perf env PMU mappings/capabilities, evlist/event/sample plumbing, and raw sample payload layout.

Risks: correctness depends on CPU family/model and PMU capability flags being parsed accurately; raw data is cast directly to packed register unions; output behavior is very architecture-specific and brittle to format changes.

Study notes: this is a decoder, not collector. The family/model conditionals and errata comments are the key parts.
