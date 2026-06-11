# Research: sources/bpf-next/fs/proc/kcore.c

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/kcore.c`
- Purpose: implements `/proc/kcore`, an ELF-formatted live kernel memory image with headers, notes, and segment-backed reads from vmalloc, RAM, text, and optional module/vmemmap ranges.
- Important symbols/config: `kclist_head`, `kcore_nphdr`, `kcore_data_offset`, `register_mem_pfn_is_ram()`, `kclist_add()`, `kcore_update_ram()`, `read_kcore_iter()`, `open_kcore()`, `kcore_proc_ops`. Config branches include `CONFIG_HIGHMEM`, `CONFIG_SPARSEMEM_VMEMMAP`, `CONFIG_ARCH_PROC_KCORE_TEXT`, and module support.
- Dependencies/integration: uses ELF/core dump structs, memory-hotplug notifier, page-offline coordination, VMCOREINFO note data, and procfs permanent-entry plumbing. `open_kcore()` enforces `CAP_SYS_RAWIO` and lockdown via `security_locked_down(LOCKDOWN_KCORE)`.
- Risks/study notes: high-risk file for security and robustness. Reads cross raw kernel memory, so access checks, sparse/hole handling, and fallback-to-zero behavior matter. Hotplug races are handled by `kclist_lock` and `kcore_need_update`, but segment snapshots are still inherently dynamic.
