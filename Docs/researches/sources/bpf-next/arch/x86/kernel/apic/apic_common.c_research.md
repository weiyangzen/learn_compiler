# Research: sources/bpf-next/arch/x86/kernel/apic/apic_common.c

Source group: `group-000922-b97fc59e5477`
Grouped report: `Docs/researches/groups/group-000922-b97fc59e5477_research.md`

## `sources/bpf-next/arch/x86/kernel/apic/apic_common.c`
- Purpose: shared helpers used by multiple APIC driver variants.
- Important symbols:
  `apic_default_calc_apicid()` returns physical APIC IDs from `per_cpu(x86_cpu_to_apicid)`;
  `apic_flat_calc_apicid()` builds flat logical destination masks;
  `default_cpu_present_to_apicid()` translates CPU-present indices to APIC IDs and is exported for KVM;
  `default_init_apic_ldr()` programs DFR/LDR for flat logical mode.
- Dependencies: per-CPU APIC ID mappings, `apic_read()/apic_write()`, LAPIC register definitions.
- Integration role: common callback implementations plugged into `struct apic` instances in `probe_32.c`, `apic_flat_64.c`, `apic_noop.c`, `x2apic_phys.c`, `x2apic_savic.c`, and `apic_numachip.c`.
- Risks/study notes: `apic_flat_calc_apicid()` assumes a logical flat model and is only valid for drivers using logical destination mode; `default_init_apic_ldr()` directly mutates LDR/DFR, so it is specific to xAPIC-style logical routing.
