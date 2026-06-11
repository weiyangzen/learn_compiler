# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/x86/apic.c

Source group: `group-004626-f8a382f24716`
Grouped report: `Docs/researches/groups/group-004626-f8a382f24716_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/x86/apic.c`
- Purpose: tiny x86 guest-side helpers to disable APIC and enable xAPIC/x2APIC modes according to SDM requirements.
- Important symbols/config: `apic_disable()`, `xapic_enable()`, `x2apic_enable()`, APICBASE MSR bits `ENABLE`/`EXTD`, and `APIC_SPIV_APIC_ENABLED`.
- Dependencies/integration/risk/study notes: depends on `apic.h` for MSR/register helpers and constants; used by x86 guest test code that needs explicit LAPIC mode setup. Risk is direct MSR/register mutation with no feature probing here; callers must ensure hardware/KVM support and execution context are valid.
