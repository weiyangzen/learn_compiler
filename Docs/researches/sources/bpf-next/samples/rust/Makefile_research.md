# Research: sources/bpf-next/samples/rust/Makefile

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/rust/Makefile`
- Purpose / key symbols: Rust sample Kbuild file mapping config symbols to objects, adding `-I$(src)` for trace-event support, composing `rust_print` from `rust_print_main.o` plus `rust_print_events.o`, and descending into `hostprogs` when enabled.
- Dependencies / integration / risks / study notes: integrates Rust kernel modules and one mixed Rust/C sample (`rust_print`) into the kernel build; the `ccflags-y` comment explains that the include path is needed for trace headers, so `rust_print` is the notable ABI/build-sensitive target here.
