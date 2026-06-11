# Research: sources/bpf-next/arch/x86/realmode/rm/header.S

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/realmode/rm/header.S`
Purpose: defines the immutable on-blob header consumed at runtime via `struct real_mode_header`. Important symbols: `real_mode_header`, `end_signature`, and address fields like `pa_text_start`, `pa_trampoline_header`, `pa_trampoline_pgd`, `pa_wakeup_start`. Dependencies: `pasyms.h`-derived `pa_*` symbols, config gates for AMD memory encryption, ACPI sleep, and x86_64. Integration role: the C-side setup code reads these physical offsets after relocation to find text, RO end, trampoline/wakeup headers, and reboot entrypoints. Risks/study notes: layout must match `asm/realmode.h` expectations exactly; this section is intentionally read-only.
