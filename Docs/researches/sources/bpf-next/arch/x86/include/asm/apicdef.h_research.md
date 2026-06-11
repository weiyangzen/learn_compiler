# Research: sources/bpf-next/arch/x86/include/asm/apicdef.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/apicdef.h`
- Purpose: pure constant/bitfield definition header for local APIC, IO-APIC, xAPIC/x2APIC registers, delivery modes, LVT encodings, base addresses, and APIC-ID geometry.
- Important symbols: register offsets like `APIC_ID`, `APIC_EOI`, `APIC_ICR`; helpers like `GET_APIC_VERSION()`, `SET_XAPIC_DEST_FIELD()`, `APIC_EILVTn(n)`; base macros `APIC_BASE`, `APIC_BASE_MSR`, `XAPIC_ENABLE`, `X2APIC_ENABLE`.
- Dependencies/integration: used by APIC drivers and low-level boot/interrupt code; `APIC_BASE` depends on fixmap mapping (`fix_to_virt(FIX_APIC_BASE)`).
- Risks/study notes: many macros encode hardware semantics directly, so consumers must distinguish xAPIC MMIO vs x2APIC MSR usage; 32-bit/64-bit limits differ (`MAX_LOCAL_APIC`, `BAD_APICID`), which affects topology code.
