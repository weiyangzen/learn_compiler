# Research: sources/bpftrace/src/aot/aot.cpp

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/aot/aot.cpp`
Purpose: serialize required runtime resources plus BPF ELF into a custom `.btaot` section and load it back at runtime. Important symbols: packed `Header`, `AOT_MAGIC`, `rs_hash(BPFTRACE_VERSION)`, `generate_btaot_section()`, `build_binary()` via external `objcopy`, `generate()`, and `load()` using libelf to locate/validate `.btaot`. Dependencies/integration: depends on `RequiredResources`, `BPFtrace::resources`, `BpfBytecode`, `util::find_in_path/find_near_self`, `libelf/gelf`; this is the persistence format for AOT scripts. Risks/study notes: temp section filename is fixed (`.temp_btaot`) and shell command construction uses `std::system`, so quoting/concurrency are weak; payload bounds are checked against whole file size, not section size, which is acceptable but looser than section-local validation.
