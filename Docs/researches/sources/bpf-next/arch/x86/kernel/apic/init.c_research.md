# Research: sources/bpf-next/arch/x86/kernel/apic/init.c

Source group: `group-000922-b97fc59e5477`
Grouped report: `Docs/researches/groups/group-000922-b97fc59e5477_research.md`

## `sources/bpf-next/arch/x86/kernel/apic/init.c`
- Purpose: initializes static-call trampolines for APIC operations and switches them when APIC drivers or overrides change.
- Important symbols:
  `DEFINE_APIC_CALL(...)` declares static-call slots for read/write/eoi/IPI/ICR/wakeup callbacks;
  `__x86_apic_override` stores boot-time callback overrides;
  `apic_setup_apic_calls()` initializes static calls and copies `eoi` into `native_eoi`;
  `apic_install_driver()` swaps `apic`, reapplies overrides, updates trampolines, and logs the routing backend.
- Dependencies: `struct apic`, static call infrastructure, x2APIC max-APIC-ID support.
- Integration role: dispatch layer that makes all APIC wrapper calls indirect-but-patched, avoiding repeated function-pointer dereferences in hot paths.
- Risks/study notes: correctness depends on every required callback being initialized before use; override restoration means installed drivers are not authoritative if early override state exists.
