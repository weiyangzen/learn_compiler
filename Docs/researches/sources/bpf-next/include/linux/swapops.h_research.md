# Research: sources/bpf-next/include/linux/swapops.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/swapops.h`
- Purpose: arch-independent swap entry encoding/decoding and constructors for special swap entries such as migration, device-private, hwpoison, and PTE markers.
- Important symbols/config: `SWP_TYPE_SHIFT`, `SWP_OFFSET_MASK`, PFN/migration bit layout, `swp_entry()`, `swp_type()`, `swp_offset()`, conversion helpers to PTE/PMD/radix entries, plus makers like `make_*_migration_entry()`, `make_pte_marker_entry()`, and `make_hwpoison_entry()`.
- Dependencies/integration: built on MM types and, when enabled, `swapfile.h` for migration A/D support. It bridges architecture-independent swap bookkeeping with architecture-specific `__swp_entry*` converters.
- Risks/study notes: encoding space is extremely sensitive to config and architecture bit width; mistakes here break swapcache indexing and PTE interpretation. The A/D-bit preservation path is conditional, so migration code must not assume those bits survive on all architectures.
