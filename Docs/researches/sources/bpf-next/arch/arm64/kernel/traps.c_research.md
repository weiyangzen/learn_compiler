# Research: sources/bpf-next/arch/arm64/kernel/traps.c

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/traps.c`
Purpose: central arm64 synchronous/asynchronous trap handling and signal/oops plumbing. Important visible pieces are the AArch32 condition-check table, `die()`/`arm64_notify_die()`, instruction-skip helpers, undefined/BTI/GCS/FPAC/MOPS handlers, user SYS/CP15 trap dispatch tables, SError and stack-overflow panic paths, ESR class strings, and BRK handlers for BUG/CFI/KASAN/UBSAN. Dependencies are extensive: ESR decoding, timer and cpufeature emulation, debug monitors, EFI exception fixups, ptrace register helpers, PAC stripping, KASAN/UBSAN/CFI subsystems, and signal APIs. Risks are concentrated in ABI-precise decoding and recovery: many branches depend on exact ESR bit patterns, compat CP15 handling must honor IT-state conditional execution, and user cache-maintenance emulation manually toggles TTBR0 while validating untagged user addresses.
