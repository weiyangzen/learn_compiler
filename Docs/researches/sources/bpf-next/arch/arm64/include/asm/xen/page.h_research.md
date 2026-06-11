# Research: sources/bpf-next/arch/arm64/include/asm/xen/page.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/asm/xen/page.h`
Purpose: Xen page helpers for arm64.

Important symbols/configuration: includes Xen ARM page definitions and defines `xen_kernel_unmapped_at_usr()` via `arm64_kernel_unmapped_at_el0()`.

Dependencies/integration: bridges Xen assumptions to arm64 KPTI/unmapped-at-EL0 state.

Risks/study notes: tiny adapter, but it exposes kernel/user mapping policy to Xen code.
