# Research: sources/bpf-next/arch/parisc/kernel/Makefile

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/kernel/Makefile`
Purpose: build composition for `arch/parisc/kernel`.

Important symbols/configuration:
- Core object list includes entry, traps, firmware, signal, unwind, patch, vdso, etc.
- Removes ftrace instrumentation from selected low-level objects.
- Config-gated objects for SMP, PCI, modules, compat 32-bit, audit, perf, topology, jump label, kprobes, kexec, vdso32/vdso64.

Dependencies/integration:
- Central link-time composition and per-object flag control.

Risks/study notes:
- Low-level objects excluded from ftrace indicate recursion/safety concerns.
- `obj64-y` compat audit hook only builds under 64-bit audit.
