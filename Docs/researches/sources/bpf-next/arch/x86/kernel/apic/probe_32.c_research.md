# Research: sources/bpf-next/arch/x86/kernel/apic/probe_32.c

Source group: `group-000922-b97fc59e5477`
Grouped report: `Docs/researches/groups/group-000922-b97fc59e5477_research.md`

## `sources/bpf-next/arch/x86/kernel/apic/probe_32.c`
- Purpose: 32-bit APIC driver selection and default logical-mode APIC backend.
- Important symbols:
  `apic_default` is the initial logical flat driver using MMIO xAPIC access and logical destination IPIs;
  `default_get_apic_id()` adapts APIC ID width based on APIC version / `X86_FEATURE_EXTD_APICID`;
  early param `apic=` can install a named driver before auto-probe;
  `x86_32_probe_apic()` scans `__apicdrivers` until one probes true.
- Dependencies: APIC driver table emitted by `apic_driver(...)`, logical IPI helpers, Xen headers, ACPI/IO-APIC context.
- Integration role: 32-bit entry point for APIC backend selection, parallel to `probe_64.c`.
- Risks/study notes: probe ordering is authoritative; if no driver matches, code panics; command-line selection happens before verbosity parsing reuses the same `apic` parameter.
