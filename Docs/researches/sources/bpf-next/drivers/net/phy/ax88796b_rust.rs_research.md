# Research: sources/bpf-next/drivers/net/phy/ax88796b_rust.rs

Source group: `group-002692-70331273f5bb`
Grouped report: `Docs/researches/groups/group-002692-70331273f5bb_research.md`

## `sources/bpf-next/drivers/net/phy/ax88796b_rust.rs`
- Purpose: Rust reimplementation of the Asix driver, selected by Kconfig as a reference/alternate implementation.
- Important symbols: `kernel::module_phy_driver!` registers three Rust `Driver` impls; `asix_soft_reset()` mirrors the C reset workaround; `PhyAX88772A::read_status()` and `link_change_notify()` closely reproduce the AX88772A logic from the C driver.
- Dependencies/integration: requires Rust phylib abstractions and is mutually selected in the parent `Makefile` instead of `ax88796b.o`. It uses `kernel::net::phy` C22 abstractions and UAPI constants rather than direct C helpers.
- Risks/study notes: behavior is intentionally near-parity with the C file, so divergence review should be line-by-line. This is a useful study target for how Linux Rust PHY drivers map common phylib concepts into traits and typed methods.
