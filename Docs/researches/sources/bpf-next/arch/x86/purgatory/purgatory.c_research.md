# Research: sources/bpf-next/arch/x86/purgatory/purgatory.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/purgatory/purgatory.c`
C payload run between kernels: computes SHA-256 across configured `purgatory_sha_regions[]` and halts forever on mismatch, otherwise returns to continue handoff. Dependencies are the embedded digest/region metadata, in-tree SHA256 code, and minimal string/mem helpers from the compressed boot code. Study note: `warn()` is stubbed only to satisfy reused helper objects.
