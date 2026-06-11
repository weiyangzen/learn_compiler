# Research: sources/bpf-next/arch/x86/purgatory/setup-x86_64.S

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/purgatory/setup-x86_64.S`
Entry point for x86_64 purgatory: sets up a flat GDT and a private stack, calls `purgatory()` for digest verification, then jumps to `entry64` for register-based transfer. Integration is the narrow bridge between checksum verification and the final machine-state jump.
