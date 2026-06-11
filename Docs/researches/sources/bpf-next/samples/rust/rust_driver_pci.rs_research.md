# Research: sources/bpf-next/samples/rust/rust_driver_pci.rs

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/rust/rust_driver_pci.rs`
- Purpose / key symbols: Rust PCI sample for `pci-testdev`; defines typed register layouts with `register!`, maps BAR0, runs a small device-side test via `testdev`, and dumps a few config-space registers with additional local register definitions.
- Dependencies / integration / risks / study notes: depends on PCI enable/master, sized I/O BAR mapping, typed config-space and MMIO register helpers, and bound/unbind lifecycle; integration role is strong ABI demonstration because the `register!` blocks encode offsets and bitfields explicitly; study note is that `unbind` resets device state by rewriting the test index, so teardown behavior is intentionally device-aware.
