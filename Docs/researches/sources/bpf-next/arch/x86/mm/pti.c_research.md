# Research: sources/bpf-next/arch/x86/mm/pti.c

Source group: `group-000950-2fe02443736a`
Grouped report: `Docs/researches/groups/group-000950-2fe02443736a_research.md`

## `sources/bpf-next/arch/x86/mm/pti.c`
Purpose: Kernel Page Table Isolation (PTI/KPTI) boot-time enablement and shadow user-page-table cloning for kernel entry text, shared areas, vsyscall, and optional kernel image text.

Important symbols/configuration:
- PTI mode state: `PTI_AUTO`, `PTI_FORCE_OFF`, `PTI_FORCE_ON`.
- Boot parsing:
  - `pti=` via `pti_parse_cmdline()`
  - `nopti` via `pti_parse_cmdline_nopti()`
- Boot decision: `pti_check_boottime_disable()`, which disables PTI for Xen PV or if attack vector is already mitigated.
- Shadow-table helpers:
  - `__pti_set_user_pgtbl()`
  - `pti_user_pagetable_walk_p4d/pmd/pte()`
- Cloning:
  - `pti_clone_pgtable()`
  - `pti_clone_p4d()`
  - `pti_clone_user_shared()`
  - `pti_clone_entry_text()`
  - `pti_clone_kernel_text()`
- Setup/finalization:
  - `pti_init()`
  - `pti_finalize()`
- Related helpers: `pti_setup_vsyscall()`, `pti_setup_espfix64()`, `pti_set_kernel_image_nonglobal()`.

Dependencies:
- CPU bug/feature detection: meltdown, PCID, PGE, INVLPGB, FRED.
- Existing kernel page tables via `lookup_address()` and `set_memory_*()` APIs.
- User shadow PGD helpers like `kernel_to_user_pgdp()` and `pgdp_maps_userspace()`.

Integration role:
- Critical mitigation layer separating user and kernel mappings while selectively sharing entry code and safe support regions.

Risks:
- Shadow user tables do not automatically mirror arbitrary later kernel PGD additions; comments explicitly warn about this.
- Late text cloning handles split-vs-large PMD transitions; wrong ordering could expose stale permissions.
- Global-kernel-image mapping tradeoff is policy-heavy and depends on PCID/K8/RANDSTRUCT conditions.

Study notes:
- `pti_init()` sets the early baseline; `pti_finalize()` re-clones after `free_initmem()` and `mark_readonly()`.
- `__pti_set_user_pgtbl()` is the key rule for making kernel PGD entries visible to user CR3 while forcing NX in kernel copies of user mappings.
