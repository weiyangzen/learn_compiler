# Research: sources/bpf-next/arch/x86/boot/compressed/pgtable_64.c

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/pgtable_64.c`
Implements early 5-level paging transition logic for the decompressor, including low-memory trampoline placement (`find_trampoline_placement()`), runtime detection of `LA57`, and `configure_5level_paging()` to switch between 4-level and 5-level paging. It depends on sanitized boot params, EFI signature checks, e820 RAM enumeration, and trampoline code/data from startup objects; key risk is that it edits CR3/CR4 and copies code into reclaimed low memory, so placement correctness, 32-bit addressability, and preserving overwritten trampoline bytes are all critical.
