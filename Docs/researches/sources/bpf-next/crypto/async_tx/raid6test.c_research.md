# Research: sources/bpf-next/crypto/async_tx/raid6test.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/async_tx/raid6test.c`
- Self-test module for asynchronous RAID-6 recovery paths. It allocates `NDISKS+3` pages, fills data with `get_random_bytes()`, generates initial syndrome via `async_gen_syndrome()`, then exercises `async_xor()`, `async_raid6_datap_recov()`, `async_raid6_2data_recov()`, and `async_syndrome_val()` across selected disk-count corner cases and all two-disk failure pairs.
- Its role is validation of async_tx RAID-6 recovery behavior, especially DMA-continuation edge cases called out in comments for 4/5, 11/12, 24, and full-`NDISKS` tests. Risks/study notes: timeouts are only logged, module init always returns `0` after running tests, and correctness hinges on page content comparisons plus syndrome revalidation rather than richer diagnostics.
