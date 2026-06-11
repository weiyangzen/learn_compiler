# Research: sources/bpf-next/samples/rust/rust_soc.rs

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/rust/rust_soc.rs`
- Purpose / key symbols: platform-driver sample that registers SoC attributes (`machine`, `family`, `revision`, `serial_number`, `soc_id`) through `soc::Registration` on probe.
- Dependencies / integration / risks / study notes: depends on platform bus, ACPI/OF matching, `CString`, and SoC bus support selected by Kconfig; integration role is concise demonstration of publishing SoC identity via the kernel SoC framework; no hardware I/O is present.
