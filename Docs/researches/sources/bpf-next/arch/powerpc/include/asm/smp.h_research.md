# Research: sources/bpf-next/arch/powerpc/include/asm/smp.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/smp.h`
- Main PowerPC SMP interface header.
- It defines boot CPU identifiers, per-CPU topology masks, the `smp_ops_t` platform-ops table, SMP message IDs, NMI IPI hooks, CPU bring-up/hotplug entry points, raw/hard CPU ID accessors, topology helpers (`cpu_sibling_mask`, `cpu_core_mask`, `cpu_smt_mask`), and secondary-spinloop symbols.
- Dependencies include threads/cpumask/kernel/irqreturn plus `paca.h` on PPC64 and `percpu.h`; integration spans scheduler topology, IPI delivery, platform SMP backends, hotplug, and timebase coordination.
- Risks/study notes: `raw_smp_processor_id()` differs sharply between 32-bit and 64-bit; some helpers degrade to UP stubs, so callers must not assume SMP-only state exists; message numbering is tied to interrupt-controller expectations.
