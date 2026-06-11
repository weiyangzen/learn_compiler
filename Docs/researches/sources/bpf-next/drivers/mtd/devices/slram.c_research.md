# Research: sources/bpf-next/drivers/mtd/devices/slram.c

Source group: `group-002331-01860d2023c7`
Grouped report: `Docs/researches/groups/group-002331-01860d2023c7_research.md`

## `sources/bpf-next/drivers/mtd/devices/slram.c`
- Purpose: Maps unused system RAM ranges into MTD devices via module parameters or built-in kernel command line.
- Important symbols: `register_device()` allocates a per-device `mtd_info` plus `slram_priv_t`, maps memory with `memremap()`, and registers `MTD_RAM`; `parse_cmdline()` interprets `<name>,<start>,<end/+length>` and supports `K/M` suffixes; `slram_erase/read/write/point` are direct memory operations.
- Dependencies: MTD core, `memremap`, module/built-in command-line parsing.
- Integration role: Similar to `phram`, but specifically targets RAM excluded from normal kernel use and supports multiple devices through the `map=` parameter convention.
- Risks/study notes: only contiguous regions work; mapping failure or invalid parameters tears down all devices via `unregister_devices()`; cached/uncached attributes are chosen by `memremap()` flags rather than DT properties.
