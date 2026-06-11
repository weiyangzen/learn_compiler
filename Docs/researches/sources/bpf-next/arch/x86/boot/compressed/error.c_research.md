# Research: sources/bpf-next/arch/x86/boot/compressed/error.c

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/error.c`
- Purpose: central warning/error/panic reporting for the decompressor.
- Important symbols/configuration: `warn()`, `error()`, EFI-stub-only `panic()`.
- Dependencies/integration: relies on `error_putstr()`/`vsnprintf()` from the compressed boot environment and EFI libstub when enabled.
- Integration role: all fatal decompressor failures funnel here; `error()` halts forever with `hlt`.
- Risks: hard-stop behavior means any caller using `error()` is non-recoverable; `panic()` buffer is fixed 1024 bytes.
- Study notes: `warn()` only prints, while `error()` adds `" -- System halted"` and never returns.
