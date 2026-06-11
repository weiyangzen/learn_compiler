# Research: sources/bpf-next/kernel/liveupdate/kexec_handover.c

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/liveupdate/kexec_handover.c`
- Purpose/integration: core Kexec Handover implementation. Tracks preserved memory in a custom radix tree, reserves scratch regions, builds/parses KHO FDT metadata, exposes preservation APIs for folios/pages/vmalloc/subtrees, and integrates with `kexec_file_load`.
- Key symbols/deps: enable path via `kho_enable`, `early_param("kho")`, `kho_reserve_scratch()`, `kho_populate()`, `kho_memory_init()`, `kho_fill_kimage()`, `kho_locate_mem_hole()`; preservation APIs `kho_preserve_*`, `kho_restore_*`, `kho_add/remove_subtree()`, `kho_alloc_preserve()`; metadata flow uses libfdt and ABI headers under `linux/kho/abi/*`; debugfs hooks and scratch overlap helpers come from `kexec_handover_internal.h`.
- Risks/study notes: this file mixes early boot, memblock, page allocator, CMA, vmalloc, and ABI serialization, so ordering is the dominant risk. The radix encoding/decoding and preserved-page `page->private` tagging are ABI-critical. Vmalloc preservation has nuanced assumptions: same ordering, supported vmalloc flags only, and chunk metadata itself is preserved through KHO.
