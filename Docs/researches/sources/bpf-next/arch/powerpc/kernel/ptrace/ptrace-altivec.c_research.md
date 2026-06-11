# Research: sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-altivec.c

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-altivec.c`
Purpose: Altivec/VMX regset implementation for ptrace and core-note export.

Important symbols/configuration: `vr_active()` reports availability based on `used_vr`; `vr_get()` and `vr_set()` marshal 32 vector registers plus `vscr` and `vrsave` into the historical ABI layout; `BUILD_BUG_ON()` enforces contiguous in-memory layout.

Dependencies/integration: used by `REGSET_VMX` entries in `ptrace-view.c`; depends on `flush_altivec_to_thread()` and thread VMX state layout.

Risks: ABI layout is fixed and intentionally odd (`vrsave` only low word); any structure layout change must preserve compile-time assumptions.

Study notes: this file preserves compatibility with old PPC32 ptrace and signal formats, not just native kernel layout.
