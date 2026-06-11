# Research: sources/bpf-next/tools/gpio/Makefile

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/gpio/Makefile`
- Builds four GPIO user tools: `lsgpio`, `gpio-hammer`, `gpio-event-mon`, and `gpio-watch`. It normalizes `srctree`, disables built-in make rules, adds `-D_GNU_SOURCE -I$(OUTPUT)include`, and reuses the kernel tools build system via `tools/build/Makefile.include`.
- `prepare` materializes `$(OUTPUT)include/linux/gpio.h` as a symlink to the UAPI header, which is the ABI anchor for the C sources. `gpio-utils` is built as a shared intermediate object for multiple binaries; `gpio-watch` is standalone.
- Integration note: this Makefile is designed to work both in-tree and from selftests/out-of-tree contexts. Risk: build correctness depends on generated/symlinked UAPI headers matching the running kernel ABI.
