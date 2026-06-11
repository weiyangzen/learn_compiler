# Research: sources/bpf-next/arch/powerpc/sysdev/xive/xive-internal.h

Source group: `group-000854-95799ba161a3`
Grouped report: `Docs/researches/groups/group-000854-95799ba161a3_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/xive/xive-internal.h`
- Purpose: private interface between the common XIVE core and backend implementations.
- Important symbols/config: sentinel IRQ values `XIVE_BAD_IRQ`/`XIVE_MAX_IRQ`, per-CPU state `struct xive_cpu`, backend vtable `struct xive_ops`, helper `xive_alloc_order()`, and externs for `xive_cmdline_disabled` and `xive_has_save_restore`.
- Dependencies: visible dependence on `struct xive_irq_data`, `struct xive_q`, OF nodes, seq_file/debugfs types, and SMP-only IPI hooks from public PowerPC XIVE headers.
- Integration role: defines the contract backends must satisfy. The common code calls function pointers here for IRQ population/configuration, queue setup, CPU lifecycle, pending-update, ESB access, and optional SMP/debug support.
- Risks: several callbacks are optional in practice (`prepare_cpu`, `sync_source`, debug hooks), so callers rely on NULL checks rather than type-level guarantees. Backend authors must preserve subtle semantics around queue initialization and source synchronization.
- Study notes: this header is the best map of subsystem layering. Read it before `common.c`, then compare `xive_native_ops` and `xive_spapr_ops` against it.
