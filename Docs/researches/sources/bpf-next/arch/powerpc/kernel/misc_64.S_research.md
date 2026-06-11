# Research: sources/bpf-next/arch/powerpc/kernel/misc_64.S

Source group: `group-000821-d521aeff663a`
Grouped report: `Docs/researches/groups/group-000821-d521aeff663a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/misc_64.S`
Purpose: 64-bit assembly miscellany: byte-swap helper, a set of real-mode device access helpers, PMac/PA Semi/SCOM routines, and kexec transition code.

Important symbols/configuration: `__bswapdi2` provides compiler runtime support; `real_readb`/`real_writeb` and PASemi variants perform MMU-off device accesses; `scom970_read/write` issue SCOM transactions on PMac64; `kexec_wait`, `kexec_smp_wait`, `real_mode`, and `kexec_sequence` orchestrate secondary CPU parking, MMU-off transition, low-memory copy, and jump into the new kernel. `CONFIG_KEXEC_CORE`, `CONFIG_PPC_BOOK3E_64`, and platform configs enable large chunks.

Dependencies/integration: interacts with PACA state, low-level MSR/SRR manipulation, kexec copy helpers, and platform-specific hardware SPRs.

Risks: kexec paths are terminal, real-mode, and architecture-specific; Book3E needs a temporary identity TLB; the helpers assume interrupts are already controlled and that copied low-memory stubs are valid for the next kernel.

Study notes: split the file mentally into runtime helper fragments and the kexec handoff path; `real_mode` is the bridge between them.
