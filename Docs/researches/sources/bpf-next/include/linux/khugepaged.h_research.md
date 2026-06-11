# Research: sources/bpf-next/include/linux/khugepaged.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/khugepaged.h`
- Purpose: public interface for the khugepaged background collapsing logic used by transparent huge pages.
- Important symbols/config: `CONFIG_TRANSPARENT_HUGEPAGE` gates real functionality. Exported pieces include sysfs attributes (`khugepaged_attr_group`), lifecycle helpers, VMA entry hooks, a THP collapse helper, and `khugepaged_max_ptes_none`.
- Integration role: MM code uses `khugepaged_fork()`, `khugepaged_exit()`, `khugepaged_enter_vma()`, and `collapse_pte_mapped_thp()` to coordinate process/VMA state with the khugepaged daemon.
- Risks/study notes: the inline wrappers rely on `mm_flags_test(MMF_VM_HUGEPAGE, ...)`; if that flag bookkeeping is wrong elsewhere, khugepaged participation silently changes. In the disabled configuration almost everything becomes a stub, so call sites must tolerate no-op behavior.
