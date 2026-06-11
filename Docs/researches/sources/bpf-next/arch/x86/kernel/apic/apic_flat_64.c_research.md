# Research: sources/bpf-next/arch/x86/kernel/apic/apic_flat_64.c

Source group: `group-000922-b97fc59e5477`
Grouped report: `Docs/researches/groups/group-000922-b97fc59e5477_research.md`

## `sources/bpf-next/arch/x86/kernel/apic/apic_flat_64.c`
- Purpose: default x86-64 “physical flat” APIC driver using MMIO LAPIC access and physical destinations.
- Important symbols:
  `apic_physflat` defines `struct apic` callbacks;
  `physflat_get_apic_id()` extracts bits 24..31 from LAPIC ID register;
  exported global `apic` initially points to this driver.
- Dependencies: common APIC helpers (`default_cpu_present_to_apicid`, `apic_default_calc_apicid`) and low-level native MMIO callbacks (`native_apic_mem_*`, `native_apic_icr_*`).
- Integration role: baseline APIC backend until another driver is selected by probe/OEM checks; supplies physical-mode IPI routing and MMIO LAPIC access for 64-bit systems.
- Risks/study notes: `probe()` and MADT OEM check always return true, so driver ordering matters; max APIC ID is capped at `0xFE`, unlike x2APIC/Numachip drivers.
