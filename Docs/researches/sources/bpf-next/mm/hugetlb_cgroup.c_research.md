# Research: sources/bpf-next/mm/hugetlb_cgroup.c

Source group: `group-004000-3b3fdab236c8`
Grouped report: `Docs/researches/groups/group-004000-3b3fdab236c8_research.md`

## `sources/bpf-next/mm/hugetlb_cgroup.c`
- Purpose: hugetlb-specific cgroup controller implementation for both actual usage and reservation usage, with cgroup v1/v2 file interfaces.
- Important symbols/state: `root_h_cgroup`, per-hstate `page_counter` arrays `hugepage[]` and `rsvd_hugepage[]`, per-node usage storage `nodeinfo[]`, event counters/files, and generated `struct cftype` tables from `hugetlb_dfl_tmpl` / `hugetlb_legacy_tmpl`.
- Dependencies: uses generic cgroup/page-counter APIs, `for_each_hstate`, folio cgroup tags from hugetlb core, and reservation metadata (`resv_map`, `file_region`) for deferred uncharge.
- Integration role: hugetlb core calls charge/commit/uncharge helpers around reservation creation, folio allocation, folio free, migration, and VMA teardown. This file also registers the user-visible cgroup knobs and stats for each hugepage size.
- Risks: reservation charges carry `css` refs and are not reparented, so refcount handling is subtle; usage migration during cgroup offline walks active hugepage lists under `hugetlb_lock`; node usage is maintained manually and depends on callers holding the right lock; file-region uncharge behavior differs from private-map `resv_map` uncharge behavior.
- Study notes: the API shape matters: `charge_cgroup*()` reserves counter space, `commit_charge*()` binds the folio to the cgroup, `uncharge_*()` releases either folio-backed or reservation-only state. The file-generation macros encode per-hstate files without hardcoding each size.
