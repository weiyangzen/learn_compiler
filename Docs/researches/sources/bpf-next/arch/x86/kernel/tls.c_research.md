# Research: sources/bpf-next/arch/x86/kernel/tls.c

Source group: `group-000932-e2e6afcdab61`
Grouped report: `Docs/researches/groups/group-000932-e2e6afcdab61_research.md`

## `sources/bpf-next/arch/x86/kernel/tls.c`
- Purpose: x86 TLS GDT slot management for `set_thread_area`/`get_thread_area` and regset export/import.
- Important symbols/config: `do_set_thread_area()`, `do_get_thread_area()`, `set_tls_desc()`, `tls_desc_okay()`, `regset_tls_*()`; uses `GDT_ENTRY_TLS_MIN/MAX`.
- Dependencies: descriptor helpers (`fill_ldt`, `desc_empty`, `get_desc_base/limit`), user_desc ABI, current-thread GDT reload, nospec array indexing.
- Integration role: implements legacy TLS ABI and ptrace/regset exposure for per-thread TLS descriptors.
- Risks/study notes: descriptor validation rejects 16-bit TLS, code segments, and non-present segments; special-case acceptance of “all zero” descriptors preserves historical userspace expectations; x86_64 must refresh live segment registers if the current selector was modified.
