# Research: sources/bpf-next/arch/sparc/include/asm/compat_signal.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/compat_signal.h`
Purpose: SPARC compat signal-action layout definitions. Important symbols: `struct __new_sigaction32`, `struct __old_sigaction32`. Dependencies: `CONFIG_COMPAT`, `compat_sigset_t`, native `<asm/signal.h>`. Integration role: supports translation between 32-bit userspace signal ABI and kernel internal forms. Risks/study notes: only present under compat builds.
