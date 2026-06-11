# Research: sources/bpf-next/arch/powerpc/platforms/chrp/smp.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/chrp/smp.c`
Purpose: SMP callbacks for CHRP systems with OpenPIC.

Important symbols/configuration: `smp_chrp_kick_cpu()` writes CPU ID to `KERNELBASE` and flushes it; `chrp_smp_ops` delegates probe/message passing/setup to MPIC and timebase sharing to RTAS.

Dependencies: MPIC SMP helpers, RTAS timebase helpers, low-level memory-coherency assumptions around `KERNELBASE`.

Integration role: plugged from `setup.c` when MPIC-backed SMP is present.

Risks: the CPU kick path is very hardware/boot-protocol specific and opaque without the secondary CPU startup code. No NMI IPI support.

Study notes: minimal glue; important mostly because `setup.c` conditionally avoids it on Pegasos.
