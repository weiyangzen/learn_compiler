# Research: sources/bpf-next/drivers/gpu/nova-core/falcon/gsp.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/falcon/gsp.rs`
- Purpose: defines the GSP Falcon engine register bases and a couple of GSP-specific Falcon helpers.
- Important symbols: `Gsp` engine type, `RegisterBase<PFalconBase>` at `0x00110000`, `RegisterBase<PFalcon2Base>` at `0x00111000`, `clear_swgen0_intr`, `check_reload_completed`.
- Dependencies: generic `Falcon<Gsp>`, BAR0 register access, scratch-register polling.
- Integration role: binds generic Falcon operations to GSP MMIO ranges and adds boot/reload-specific status helpers used by GSP startup flows.
- Risks: `check_reload_completed` returns `Result<bool>` but only ever maps success to `true`; timeout/error detail is in the `Err` path only.
- Study notes: this file is tiny because most behavior lives in the generic Falcon layer plus chipset HALs.
