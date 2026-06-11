# Research: sources/bpf-next/kernel/time/namespace_vdso.c

Source group: `group-003938-a1211d7015fb`
Grouped report: `Docs/researches/groups/group-003938-a1211d7015fb_research.md`

## `sources/bpf-next/kernel/time/namespace_vdso.c`
- Purpose: builds and manages per-time-namespace VVAR data so VDSO clock reads can apply namespace offsets in userspace.
- Important symbols/config:
  - `timens_setup_vdso_clock_data()`: writes `VDSO_CLOCKMODE_TIMENS` and fills per-clock offsets for MONOTONIC/RAW/COARSE and BOOTTIME/ALARM.
  - `timens_set_vvar_page()`: lazily freezes offsets and initializes namespace VVAR contents.
  - `vdso_join_timens()`: zaps VVAR mappings so faults rebuild them with time-namespace layout.
  - Exported integration helpers: `find_timens_vvar_page()`, `timens_commit()`, `timens_vdso_alloc_vvar_page()`, `timens_vdso_free_vvar_page()`.
- Dependencies/integration:
  - Uses VDSO datastore layout (`struct vdso_time_data`, `struct vdso_clock`), MM/VMA traversal, and special VVAR mapping detection.
  - Called from namespace install/fork path to synchronize MM mappings with namespace membership.
- Risks/study notes:
  - Layout intentionally swaps VVAR/TIMENS page positions for time-namespaced tasks; correctness relies on VDSO-side `clock_mode` detection.
  - `find_timens_vvar_page()` warns and returns `NULL` for remote access attempts, matching special-mapping protection assumptions.
  - Offsets become immutable once the VVAR page is initialized.
