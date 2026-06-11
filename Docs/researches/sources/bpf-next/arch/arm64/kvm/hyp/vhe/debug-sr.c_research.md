# Research: sources/bpf-next/arch/arm64/kvm/hyp/vhe/debug-sr.c

Source group: `group-000738-71a774e448f6`
Grouped report: `Docs/researches/groups/group-000738-71a774e448f6_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/vhe/debug-sr.c`
- Purpose: thin VHE wrappers for debug state switching.
- Important symbols: `__debug_switch_to_guest()` and `__debug_switch_to_host()`.
- Dependencies: both delegate to `__debug_switch_to_guest_common()` / `__debug_switch_to_host_common()` from `hyp/debug-sr.h`.
- Integration role: VHE-specific entry points used by the world-switch code in `switch.c`.
- Risks: no local logic; correctness is entirely in the shared common helpers.
- Study notes: this file exists mainly to provide the VHE hyp link targets.
