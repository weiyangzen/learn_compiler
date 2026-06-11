# Research: sources/bpf-next/tools/perf/trace/beauty/arch/x86/include/asm/irq_vectors.h

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/arch/x86/include/asm/irq_vectors.h`
Purpose: vendored x86 IRQ-vector layout header used as source material for trace beautifiers and related generated tables. Important content is the macro taxonomy (`FIRST_EXTERNAL_VECTOR`, `FIRST_SYSTEM_VECTOR`, APIC vectors, `NR_IRQS` sizing logic) and heavy compile-time dependence on config macros like `CONFIG_X86_LOCAL_APIC`, `CONFIG_X86_IO_APIC`, and `CONFIG_PCI_MSI`. Study note: this is ABI/config-definition input, not executable code; generated consumers must tolerate config-gated omissions.
