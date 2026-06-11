# Research: sources/bpf-next/arch/x86/kernel/cpu/bhyve.c

Source group: `group-000923-a33962e94028`
Grouped report: `Docs/researches/groups/group-000923-a33962e94028_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/bhyve.c`
- Purpose: Bhyve hypervisor detection and guest enlightenment registration.
- Important symbols/configuration: `bhyve_detect()`, `bhyve_features()`, `bhyve_ext_dest_id()`, `bhyve_x2apic_available()`, `x86_hyper_bhyve`, CPUID signature `"bhyve bhyve "`, feature bit `CPUID_BHYVE_FEAT_EXT_DEST_ID`.
- Dependencies: hypervisor CPUID discovery helpers, `X86_FEATURE_HYPERVISOR`, x86 hypervisor registration structure.
- Integration role: identifies Bhyve guests, advertises unconditional x2APIC availability, and exposes MSI extended destination ID support based on a Bhyve-specific CPUID leaf.
- Risks: behavior is intentionally minimal; feature detection depends entirely on CPUID leaf availability and reported max leaf.
- Study notes: this is a thin hypervisor descriptor file, parallel in shape to other guest backends like ACRN.
