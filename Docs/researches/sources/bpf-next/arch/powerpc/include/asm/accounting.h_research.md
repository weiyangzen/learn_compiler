# Research: sources/bpf-next/arch/powerpc/include/asm/accounting.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/accounting.h`
Purpose: Declares per-CPU/accounting state used for PowerPC time accounting.

Important symbols/configuration: `struct cpu_accounting_data` with unscaled/scaled user/system times, IRQ/steal/idle accounting, and timebase snapshots.

Dependencies: `CONFIG_ARCH_HAS_SCALED_CPUTIME` toggles extra SPURR-based fields.

Integration role: Shared state container for scheduler/accounting code that samples TB/SPURR and accumulates cputime between ticks.

Risks: Layout changes affect per-CPU storage users; semantics depend on external code maintaining `starttime`/`startspurr` coherently.

Study notes: No behavior here, only a data contract.
