# Research: sources/bpf-next/include/linux/leafops.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/leafops.h`
Introduces a software-defined “leaf entry” abstraction over non-present PTE/PMD encodings such as swap, migration, device-private, hwpoison, and marker entries. Key APIs convert between page table entries and `softleaf_t`, classify entry types, extract PFNs/markers, and provide PMD helpers for THP migration/device-private cases.

Dependencies are MM internals (`mm_types.h`, `swapops.h`, `swap.h`) plus many config gates (`CONFIG_MIGRATION`, `CONFIG_DEVICE_PRIVATE`, `CONFIG_MEMORY_FAILURE`, `CONFIG_ARCH_ENABLE_THP_MIGRATION`). The integration role is to centralize page-table leaf metadata decoding so MM code does not open-code swap-entry bit interpretation; risks are arch/config-specific semantics, temporary reliance on `swp_entry_t` encoding, and the migration-sync ordering requirements around folio split/lock state.
