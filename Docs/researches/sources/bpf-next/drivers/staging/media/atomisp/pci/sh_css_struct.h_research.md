# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_struct.h

Source group: `group-003332-3c7be102bf8b`
Grouped report: `Docs/researches/groups/group-003332-3c7be102bf8b_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_struct.h`
Purpose: defines the global `struct sh_css` runtime container and `extern struct sh_css my_css`. It holds active/all pipe arrays, allocator hooks, flush hooks, ISP2401 extended alloc/free hooks, continuous-capture/MIPI bookkeeping, IRQ mode, SP binary address, and hardware type (`IPU_2400`/`IPU_2401`).

Integration role: shared global process state for the CSS host stack. Dependencies include public pipe/frame/queue/IRQ APIs and `system_local.h`.

Risks/study notes: this is a classic global-state nexus; comments already note array sizing ambiguity (`active_pipes` vs max SP threads), and the embedded function pointers mean allocator behavior is runtime-swappable.
