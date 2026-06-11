# Research: sources/bpf-next/arch/powerpc/sysdev/xive/common.c

Source group: `group-000854-95799ba161a3`
Grouped report: `Docs/researches/groups/group-000854-95799ba161a3_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/xive/common.c`
- Purpose: core PowerPC XIVE host driver logic shared by backends. It owns IRQ-domain registration, per-CPU queue scanning, generic IRQ chip callbacks, CPU bringup/teardown, SMP IPI plumbing, debugfs/xmon reporting, and command-line toggles.
- Important symbols/config: global state `__xive_enabled`, `xive_cmdline_disabled`, `xive_tima`, `xive_tima_offset`, `xive_irq_priority`, `xive_store_eoi`, backend vtable `xive_ops`, IRQ domain `xive_irq_domain`, per-CPU `struct xive_cpu *xive_cpu`. The queue reader/scanner pair `xive_read_eq()` and `xive_scan_interrupts()` are the hot path.
- Dependencies: Linux IRQ core (`irq_domain`, `irq_chip`, `irq_desc`), PowerPC TIMA MMIO (`out_8`, `in_be64`), backend hooks from `struct xive_ops`, SMP/IPI helpers, debugfs/xmon. `xive_irq_data`/`xive_q` definitions come from included XIVE headers, not this file.
- Integration role: backends only provide hardware-specific operations; this file translates them into Linux IRQ behavior. `xive_core_init()` wires `ppc_md.get_irq`, creates the domain, prepares the boot CPU, and enables interrupt flow. `xive_irq_chip` is the generic chip for mapped sources; `xive_ipi_chip` is a separate per-CPU IPI chip.
- Risks: queue/accounting logic is race-sensitive. `saved_p`, `stale_p`, `count`, and `pending_count` coordinate source masking with queue occupancy; bugs here can lose interrupts or overfill queues. Hotplug paths (`xive_flush_cpu_queue()`) depend on retrigger/EOI behavior being correct for both MSIs and LSIs. `xive_irq_domain_alloc()` appears to call `irq_clear_status_flags(virq, IRQ_LEVEL)` inside a loop without `+ i`, which is worth checking.
- Study notes: trace `xive_get_irq()` -> `xive_ops->update_pending()` -> `xive_scan_interrupts()` first. Then study source-state transitions around `xive_do_source_set_mask()`, `xive_irq_eoi()`, and `xive_irq_set_vcpu_affinity()`; those functions explain most of the driver’s correctness model.
