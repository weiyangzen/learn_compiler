# Research: sources/bpf-next/arch/s390/boot/Makefile

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/boot/Makefile`
- Purpose: build system for the s390 early boot/decompressor image and final `bzImage`.
- Important symbols/config: disables sanitizers/instrumentation; forces minimum boot architecture `-march=z10`; builds a custom early-boot object set, compressed `vmlinux.bin` variants, symbol/info blobs, and `piggy.o`; compares `.boot.data` and `.boot.preserved.data` sections between `vmlinux` and boot `vmlinux`.
- Dependencies: top-level s390 make variables, objcopy/compression rules, postlink-generated `relocs.S`, and linker script `vmlinux.lds`.
- Integration/risk/study notes: section-compare rules are the notable safety check ensuring preserved boot sections match the main kernel; boot tooling is tightly coupled to exact ELF/binary section handling.
