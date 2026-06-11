# Research: sources/bpf-next/arch/x86/mm/mmap.c

Source group: `group-000949-c05c2368a0db`
Grouped report: `Docs/researches/groups/group-000949-c05c2368a0db_research.md`

## `sources/bpf-next/arch/x86/mm/mmap.c`
- Purpose: x86 mmap-layout policy, randomization, hint validation, and physical-range permission helpers.
- Important symbols/config: `task_size_32bit()/64bit()`, `arch_mmap_rnd()`, `mmap_base()` vs `mmap_legacy_base()`, `arch_pick_mmap_layout()`, `get_mmap_base()`, `mmap_address_hint_valid()`, `valid_phys_addr_range()`, and `pfn_modify_allowed()` for L1TF-related `PROT_NONE` restrictions.
- Dependencies/integration/risks/study notes: depends on personality flags, RLIMIT_STACK, compat syscall mode, `DEFAULT_MAP_WINDOW`, and physical-address validation in `physaddr.h`. Risk is subtle 5-level paging behavior: hints that cross the 47-bit boundary are intentionally rejected for non-fixed mappings to preserve old application assumptions.
