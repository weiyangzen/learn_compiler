# Research: sources/bpf-next/drivers/net/fddi/skfp/h/smc.h

Source group: `group-002678-603c0eb6bab1`
Grouped report: `Docs/researches/groups/group-002678-603c0eb6bab1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/h/smc.h`
- Purpose/integration: top-level subsystem context and cross-module type composition; `struct s_smc` is the shared mutable state for all SMT/CMT, hardware, timers, queueing, PHYs, MIB, and optional ESS/SBA.
- Important symbols/deps: embeds `smt_config`, `smt_values`, ECM/RMT/PCM/PHY arrays, event queue, SRF state, `fddi_mib`, and `s_ess`; also defines many internal structs (`s_ecm`, `s_rmt`, `s_phy`, `s_srf`, etc.) and exported driver entrypoints.
- Risks/study notes: most modules communicate indirectly by mutating `smc`, so understanding ownership of fields is essential; layout matters because comments state everything after `hw` gets zeroed by defaults initialization; compile-time feature flags change the size and meaning of the context.
