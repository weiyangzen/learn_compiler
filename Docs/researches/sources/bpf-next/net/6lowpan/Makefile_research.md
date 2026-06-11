# Research: sources/bpf-next/net/6lowpan/Makefile

Source group: `group-004023-c8b4e7d6235a`
Grouped report: `Docs/researches/groups/group-004023-c8b4e7d6235a_research.md`

## `sources/bpf-next/net/6lowpan/Makefile`
- Purpose: build wiring for the subsystem. The main `6lowpan` object is composed from `core.o iphc.o nhc.o ndisc.o`, with optional `debugfs.o`.
- Integration: each RFC6282/RFC7400 codec is emitted as its own module/object under the matching `CONFIG_6LOWPAN_*` symbol, which matches the `request_module_nowait("nhc_*")` usage in `core.c`.
- Risks/study notes: compression support can be absent even if the core is present; runtime behavior depends on both Kconfig selection and module autoload success.
