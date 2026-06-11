# Research: sources/bpf-next/arch/openrisc/kernel/vmlinux.lds.S

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/vmlinux.lds.S`
- Purpose: OpenRISC kernel linker script.
- Important symbols: output format `elf32-or1k`/`elf32-or32`, load base/offset at `PAGE_OFFSET`, section ordering, `_s_kernel_ro/_e_kernel_ro`, init/bss boundaries.
- Dependencies/integration: controls vector placement, page alignment assumptions used by boot/MMU code, and symbols consumed by setup/memory/init assembly.
- Risks/study notes: comments note many hard-coded `8192`/page assumptions. RO/RW section boundaries are important because `mm/init.c` maps kernel text RO after switching TLB handlers.
