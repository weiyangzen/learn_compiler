# Research: sources/bpf-next/arch/x86/lib/kaslr.c

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/kaslr.c`
Entropy mixer used for KASLR base/memory randomization in both compressed and regular-kernel contexts. `kaslr_get_random_long()` combines boot seed with `RDRAND`, `RDTSC`, or legacy i8254 timer reads, then diffuses bits with a multiply-add mix; `i8254()` implements the PIT fallback. Configuration split around `KASLR_COMPRESSED_BOOT` swaps in early-boot vs regular-kernel helpers (`debug_putstr`, `has_cpuflag`, `get_boot_seed`). Study note: this is intentionally early-boot-friendly code with minimal dependencies, so the entropy sources are pragmatic rather than cryptographically ambitious.
