# Research: sources/bpf-next/arch/hexagon/mm/vm_fault.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/mm/vm_fault.c`
Purpose: page-fault handling for the Hexagon VM port. Key items: `do_page_fault()` enables IRQs, finds/validates VMA access by fault type, calls `handle_mm_fault()`, handles retry/oom/sigbus/segv, and for kernel faults searches exception tables before dying; wrappers translate read/write/execute protection faults into canonical causes. Dependencies/integration: called from trap decode, depends on generic MM fault APIs and exception tables used by uaccess. Risks/study: user-mode `SEGV_MAPERR` vs `SEGV_ACCERR` handling is explicit; kernel-mode faults are only tolerated if fixup entries exist.
