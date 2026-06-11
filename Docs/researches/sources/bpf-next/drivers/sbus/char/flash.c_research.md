# Research: sources/bpf-next/drivers/sbus/char/flash.c

Source group: `group-003165-8ccead43cb97`
Grouped report: `Docs/researches/groups/group-003165-8ccead43cb97_research.md`

## `sources/bpf-next/drivers/sbus/char/flash.c`
- Purpose: miscdevice exposing OBP flash contents via read and `mmap`, primarily for firmware update tooling.
- Important symbols: global `flash` descriptor with separate read/write physical regions, `flash_mmap()`, `flash_read()`, `flash_open()/release()`, and `flash_probe()` OF parent checks.
- Dependencies: miscdevice, VM remap APIs, SPARC `upa_readb()`, and platform resources.
- Integration role: privileged low-level access path to flashprom device memory; write support is intentionally via mapped memory, not `write(2)`.
- Risks: extremely hardware-sensitive interface; single global `flash` instance and busy bit serialize access; `mmap` path distinguishes read and write windows based on VMA flags and forbids simultaneous read/write mappings when bases differ.
- Study notes: parent bus name must be `sbus`, `sbi`, or `ebus`; page protection is forced noncached before PFN remap.
