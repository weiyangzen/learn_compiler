# Research: sources/bpf-next/arch/powerpc/include/asm/unistd.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/unistd.h`
Purpose: kernel-side syscall-number wrapper plus arch capability macros (`__ARCH_WANT_*`) that select generic syscall implementations. Dependencies/integration: includes UAPI syscall numbers and branches on `CONFIG_PPC32`/`CONFIG_PPC64`; risk/study note: these flags materially shape syscall table composition and compat behavior.
