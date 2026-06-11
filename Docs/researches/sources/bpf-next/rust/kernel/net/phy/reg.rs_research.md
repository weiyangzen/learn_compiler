# Research: sources/bpf-next/rust/kernel/net/phy/reg.rs

Source group: `group-004165-c26eaf83af98`
Grouped report: `Docs/researches/groups/group-004165-c26eaf83af98_research.md`

## `sources/bpf-next/rust/kernel/net/phy/reg.rs`
- Purpose: typed PHY register access abstraction spanning Clause 22 (`C22`) and Clause 45 (`C45`/`Mmd`) register spaces via a sealed `Register` trait.
- Important symbols: `C22` defines common standard register constants plus compile-time-checked vendor register creation; `Mmd` enumerates Clause 45 devices; `C45::new` pairs device and register number; each type implements `read`, `write`, and `read_status`.
- Dependencies/integration: depends on `phy::Device`, `uapi` MDIO constants, `build_assert!`, and raw mdiobus/PHYLIB register accessors; `Device::read`/`write`/`genphy_read_status` delegate through this trait.
- Risks/study notes: register access mutably borrows `Device` because reads can update stats/state; Clause 22 vendor-register range is enforced at compile time; all operations are thin FFI wrappers, so hardware semantics and bus validity are outside Rust’s checks.
