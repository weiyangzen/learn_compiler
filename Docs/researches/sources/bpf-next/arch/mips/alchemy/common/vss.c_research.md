# Research: sources/bpf-next/arch/mips/alchemy/common/vss.c

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/alchemy/common/vss.c`
Purpose: temporary Au1300 media-block power-gating control for VSS-managed blocks.

Important symbols/configuration: `VSS_GATE`, `VSS_CLKRST`, `VSS_FTR` register layout; `__enable_block()` and `__disable_block()` implement databook-prescribed sequencing; exported `au1300_vss_block_control()` serializes access with `au1300_vss_lock` and no-ops unless running on Au1300.

Dependencies: only Alchemy MMIO/CPU-type helpers and generic spinlocks.

Integration role: board or driver code can use it until a proper clock-framework integration exists, as the file header states.

Risks: stop-gap nature is explicit; interface takes raw `block` IDs with no validation; sequencing is magic-value heavy and untested outside Au1300.

Study notes: treat this as a hardware bring-up shim rather than a mature subsystem API.
