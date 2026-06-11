# Research: sources/bpf-next/samples/rust/rust_i2c_client.rs

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/rust/rust_i2c_client.rs`
- Purpose / key symbols: platform-driver sample that manually registers an I2C client on adapter index `0` with board info `"rust_driver_i2c"` at address `0x30`; stores the parent platform device and keeps registration in devres.
- Dependencies / integration / risks / study notes: depends on platform probe, I2C adapter lookup, and `i2c::Registration`; integration role is to show how Rust code can instantiate an I2C child from another device context; visible risk is hardcoded adapter index/address, so this is demonstrative rather than deployable, and the long ACPI test comment still references `rust_driver_platform`, suggesting copied documentation.
