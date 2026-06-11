# Research: sources/bpf-next/arch/arm64/kvm/ptdump.c

Source group: `group-000739-10556196d780`
Grouped report: `Docs/researches/groups/group-000739-10556196d780_research.md`

## `sources/bpf-next/arch/arm64/kvm/ptdump.c`
Purpose: debugfs page-table dump support for KVM stage-2 and nested shadow stage-2 page tables.

Important symbols/configuration:
- `struct kvm_ptdump_guest_state`: parser state tying an `mmu` to generic ptdump machinery.
- `stage2_pte_bits[]`: textual decoding of stage-2 valid/R/W/XN/AF/block bits.
- `kvm_ptdump_guest_show()`: walks `mmu->pgt` under `mmu_lock`.
- Extra debugfs files: `ipa_range`, `stage2_levels`.
- Nested helpers: `kvm_nested_s2_ptdump_create_debugfs()` / `remove_debugfs()`.

Dependencies/integration:
- Uses generic ptdump helpers, KVM page-table walkers, `debugfs`, and `seq_file`.
- Nested shadow-MMU entries are created/removed from `nested.c`.

Risks:
- Lifetime is handled carefully with `kvm_get_kvm_safe()`/`kvm_put_kvm()`.
- Output filenames embed `VTTBR`/`VTCR` and whether nested S2 is enabled, so MMU reuse changes visible debugfs nodes.

Study notes:
- This is diagnostic-only, but useful when studying how nested shadow S2 contexts are keyed and recycled.
