# Research: sources/bpf-next/kernel/printk/Makefile

Source group: `group-003925-f2082893e5d8`
Grouped report: `Docs/researches/groups/group-003925-f2082893e5d8_research.md`

## `sources/bpf-next/kernel/printk/Makefile`
- Builds the `kernel/printk` subsystem in layers: unconditional core `printk.o`, optional safety/nbcon support under `CONFIG_PRINTK`, optional braille support under `CONFIG_A11Y_BRAILLE_CONSOLE`, and optional format indexing under `CONFIG_PRINTK_INDEX`.
- `printk_support.o` is a composite object. It always includes `printk_ringbuffer.o` when `CONFIG_PRINTK=y`, and adds `sysctl.o` only with `CONFIG_SYSCTL`. This makes the ringbuffer the shared backend for the rest of the subsystem.
- `obj-$(CONFIG_PRINTK_RINGBUFFER_KUNIT_TEST)` exposes an in-tree KUnit test object, showing the ringbuffer is designed to be tested independently from the rest of printk.
- Integration role: this file defines the feature topology of the directory. Whether nbcon, braille parsing, sysctl knobs, and debugfs indexing exist is determined here before any runtime path is reached.
- Risk/study note: config combinations matter. `CONFIG_PRINTK=n` still leaves `printk.o` built, so the codebase relies heavily on `#ifdef CONFIG_PRINTK` stubs in headers such as `internal.h` and `braille.h` to preserve linker/build correctness.
