# Research: sources/bpf-next/arch/x86/boot/compressed/error.h

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/error.h`
- Purpose: declarations and attributes for compressed boot warning/fatal routines.
- Important symbols/configuration: prototypes for `warn`, `error`, `panic`; `__noreturn`, `__cold`.
- Dependencies/integration: included across compressed boot sources needing fatal handling.
- Integration role: small interface layer keeping error semantics consistent.
- Risks: header assumes `panic()` exists even though implementation is conditional on `CONFIG_EFI_STUB`; users need matching config context.
- Study notes: `error()` takes `char *`, not `const char *`, unlike `warn()`.
