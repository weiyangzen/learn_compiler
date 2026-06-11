# Research: sources/bpf-next/tools/spi/Makefile

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/spi/Makefile`
- Purpose: out-of-tree-friendly build/install rules for SPI test utilities.
- Important symbols/configuration: `ALL_TARGETS := spidev_test spidev_fdx`, generated symlink staging under `$(OUTPUT)include/linux/spi`, inclusion of kernel toolchain make helpers.
- Dependencies: `../scripts/Makefile.include`, `tools/build/Makefile.include`, UAPI headers from `../../include/uapi/linux/spi`.
- Integration role: builds standalone userspace SPI utilities against exported kernel UAPI headers.
- Risks: relies on symlink creation into `$(OUTPUT)include`; unusual output dirs or missing permissions can break `prepare`.
- Study notes: the `$(build)=...` sub-make pattern is standard kernel-tools style for compiling per-target objects.
