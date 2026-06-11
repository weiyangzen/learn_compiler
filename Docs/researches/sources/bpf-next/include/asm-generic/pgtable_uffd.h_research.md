# Research: sources/bpf-next/include/asm-generic/pgtable_uffd.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/pgtable_uffd.h`
- Purpose: generic userfaultfd write-protect capability query and no-op fallbacks.
- Key symbols/config: `pgtable_supports_uffd_wp()`, `uffd_supports_wp_marker()`, and `pte/pmd_*uffd_wp*` helpers returning unchanged values when `CONFIG_HAVE_ARCH_USERFAULTFD_WP` is absent.
- Dependencies/integration: used by mm/userfaultfd code to gate write-protect markers and bit operations.
- Risks/study notes: architecture support is both compile-time and potentially runtime via `pgtable_supports_uffd_wp()` override.
