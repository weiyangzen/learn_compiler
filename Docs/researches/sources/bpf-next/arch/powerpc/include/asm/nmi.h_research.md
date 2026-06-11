# Research: sources/bpf-next/arch/powerpc/include/asm/nmi.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/nmi.h`
- Purpose: minimal NMI/watchdog interface header.
- Important symbols/config: watchdog interfaces are only exposed when `CONFIG_PPC_WATCHDOG`; otherwise timeout setter becomes a stub. `hv_nmi_check_nonrecoverable()` is always declared.
- Dependencies/integration: hooks into exception/NMI paths through `struct pt_regs`.
- Risks/study notes: behavior is highly Kconfig-dependent; the always-present hypervisor NMI check suggests shared exception code must call into arch/hypervisor recovery logic even without watchdog support.
