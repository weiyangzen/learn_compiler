# Research: sources/bpf-next/arch/m68k/ifpsp060/iskeleton.S

Source group: `group-000756-3aebb99b2787`
Grouped report: `Docs/researches/groups/group-000756-3aebb99b2787_research.md`

## `sources/bpf-next/arch/m68k/ifpsp060/iskeleton.S`
Equivalent integration skeleton for the 68060 integer support package: provides `_060_isp_done`, exception exits like `_060_real_chk`/`_060_real_divbyzero`, CAS/CAS2 hooks, page lock/unlock helpers, entry veneers, and the `_I_CALL_TOP` call-out table before including `isp.sa`. It depends on Linux exception-return machinery (`SAVE_ALL_INT`, `ret_from_exception`) plus 060-specific access helpers; the notable risk is in `_060_real_lock_page`, which uses `plpaw` and exception tables to pre-touch user pages and therefore bridges deeply between Motorola sample code and Linux VM semantics.
