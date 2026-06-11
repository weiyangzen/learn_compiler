# Research: sources/bpf-next/arch/powerpc/boot/libfdt-wrapper.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/libfdt-wrapper.c`
Purpose: adapter from bootwrapper DT ops to `libfdt`. Key symbols: `fdt_init()`, `expand_buf()`, `fdt_wrapper_*` functions, `check_err()`, `offset_devp()` encoding of node offsets as opaque pointers. Dependencies: `libfdt`, allocator hooks in `platform_ops`, DT op tables in `ops.h`. Role: relocates the embedded/supplied FDT into writable memory and exposes uniform DT operations to all fixup code. Risks/study: node handles are offset+1 pseudo-pointers, so they are only valid through this wrapper; buffer growth depends on `realloc`.
