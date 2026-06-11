# Research: sources/bpf-next/lib/raid/xor/xor-core.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/xor-core.c`
- Core RAID5 XOR dispatcher: defines the public `xor_gen()` API, maintains registered/forced templates, benchmarks implementations, and installs the chosen backend via a static call.
- Key symbols are `DEFINE_STATIC_CALL_NULL(xor_gen_impl, ...)`, `xor_register()`, `xor_force()`, `calibrate_xor_blocks()`, and `arch_xor_init()`. Risks/study notes: the API contract is enforced only with `WARN_ON_ONCE`, non-module builds temporarily use the first registered template until delayed calibration runs, and benchmark selection measures only the 1-source case over `BENCH_SIZE=4096`.
