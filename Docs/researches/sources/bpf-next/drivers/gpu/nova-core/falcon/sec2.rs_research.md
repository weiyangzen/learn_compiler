# Research: sources/bpf-next/drivers/gpu/nova-core/falcon/sec2.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/falcon/sec2.rs`
- Purpose: declares SEC2 as a Falcon engine with its MMIO base addresses.
- Important symbols: `Sec2`, `PFalconBase = 0x00840000`, `PFalcon2Base = 0x00841000`.
- Dependencies: generic `FalconEngine` trait and register-base mechanism.
- Integration role: allows the generic Falcon layer to operate SEC2 for booter firmware loading.
- Risks: none visible here; purely type-level binding.
- Study notes: SEC2 is used in GSP boot as the trusted loader for `booter_load`.
