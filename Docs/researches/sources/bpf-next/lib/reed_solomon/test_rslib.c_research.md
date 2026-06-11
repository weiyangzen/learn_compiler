# Research: sources/bpf-next/lib/reed_solomon/test_rslib.c

Source group: `group-003981-4eead9a23caf`
Grouped report: `Docs/researches/groups/group-003981-4eead9a23caf_research.md`

## `sources/bpf-next/lib/reed_solomon/test_rslib.c`
- Purpose: kernel test module for the generic Reed-Solomon library across many code parameter sets, padding cases, and decoder interfaces.
- Important symbols: parameter tables `Tab[]`, workspace allocator `alloc_ws()`, random codeword/error generator `get_rcw_we()`, syndrome calculator `compute_syndrome()`, `exercise_rs()` and `exercise_rs_bc()`.
- Dependencies: RS API (`init_rs`, `encode_rs16`, `decode_rs16`, `free_rs`), kernel random helpers, module params `v`, `ewsc`, `bc`.
- Integration role: validates three decode modes: correction-buffer, caller-supplied syndrome, and in-place mutation; optionally probes behavior beyond correction capacity for silent failures.
- Risks: many randomized trials can be expensive; beyond-capacity checks only flag silent decode-to-noncodeword cases, not all semantic miscorrections.
- Study notes: erasures may optionally leave the symbol intact (`ewsc`), which tests the decoder’s handling of location hints separately from corruption.
