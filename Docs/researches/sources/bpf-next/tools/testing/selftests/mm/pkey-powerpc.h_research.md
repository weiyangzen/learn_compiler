# Research: sources/bpf-next/tools/testing/selftests/mm/pkey-powerpc.h

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/pkey-powerpc.h`
Purpose: powerpc-specific pkey/AMR definitions and helpers for the generic pkey suite. Key content includes syscall numbers, AMR read/write via SPR `0xd`, page-size/platform-dependent reserved-key accounting, PowerVM detection in `arch_is_powervm()`, the large `__page_o_noops()` macro expansion for page-aligned instruction padding, and `malloc_pkey_with_mprotect_subpage()` using `__NR_subpage_prot`. Dependencies are powerpc register layout macros, filesystem checks under `/sys/firmware/devicetree`, and generic helpers from the pkey framework. Study notes: reserved-key counts differ materially across 4K vs 64K and PowerNV vs PowerVM, so this header directly affects exhaustion tests and expected capacity.
