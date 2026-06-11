# Research: sources/bpf-next/arch/x86/kernel/apic/apic_numachip.c

Source group: `group-000922-b97fc59e5477`
Grouped report: `Docs/researches/groups/group-000922-b97fc59e5477_research.md`

## `sources/bpf-next/arch/x86/kernel/apic/apic_numachip.c`
- Purpose: APIC drivers for Numascale NumaConnect/NumaConnect2 systems, including custom cross-node IPI delivery and CPU topology fixups.
- Important symbols:
  `numachip_system`, `apic_numachip1`, `apic_numachip2`, `numachip_apic_icr_write`;
  `numachip1_get_apic_id()` / `numachip2_get_apic_id()` derive wider APIC IDs from MSRs;
  `numachip_send_IPI_one()` chooses local LAPIC fast path vs external CSR-based routing;
  `numachip_system_init()` sets CSR mappings and hooks `x86_cpuinit.fixup_cpu_id` and `x86_init.pci.arch_init`.
- Dependencies: Numachip CSR/MMIO helpers, AMD-family MSRs, per-CPU APIC ID map, `struct apic` registration.
- Integration role: specialized APIC backend selected from MADT OEM IDs (`NUMASC/NCONNECT` and `NUMASC/NCONECT2`) and extends topology / PCI arch init for this hardware.
- Risks/study notes: APIC ID math differs between generation 1 and 2; external IPI writes bypass normal LAPIC ICR path for remote nodes; probe functions depend on prior driver selection or OEM check side effects.
