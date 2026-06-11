# Research: sources/bpf-next/arch/x86/include/asm/apic.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/apic.h`
- Purpose: primary x86 local-APIC interface layer; centralizes APIC/x2APIC register access, driver selection, IPI helpers, vector bitmap helpers, and topology hooks behind config guards.
- Important symbols: `struct apic` function table, global `apic`, `enum apic_intr_mode_id`, `native_apic_mem_*`, `native_apic_msr_*`, `x2apic_enabled()`, `apic_driver(sym)`, static-call declarations/wrappers like `apic_read()`, `apic_eoi()`, `__apic_send_IPI*()`.
- Dependencies/integration: pulls in APIC register defs from `apicdef.h`, feature gating from `cpufeature.h`, static-call infrastructure, posted-interrupt checks via `pi_pending_this_cpu()`, SMP/topology/boot code through many externs.
- Risks/study notes: heavy `CONFIG_X86_LOCAL_APIC` and `CONFIG_X86_X2APIC` split means callers must understand stub behavior when LAPIC is absent; `native_apic_mem_write()` uses `alternative_io()` for erratum `X86_BUG_11AP`; static-call override path (`apic_update_callback`) is hot-path sensitive and ABI-relevant for APIC driver replacements.
