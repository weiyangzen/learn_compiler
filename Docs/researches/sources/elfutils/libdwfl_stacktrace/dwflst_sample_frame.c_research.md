# Research: sources/elfutils/libdwfl_stacktrace/dwflst_sample_frame.c

Source group: `group-004714-ac5f4814affd`
Grouped report: `Docs/researches/groups/group-004714-ac5f4814affd_research.md`

## `sources/elfutils/libdwfl_stacktrace/dwflst_sample_frame.c`
Adapts a perf-style stack sample into libdwfl’s thread-unwinding interface by faking a one-thread process through `sample_thread_callbacks`; `dwflst_sample_getframes` and `dwflst_perf_sample_getframes` attach state, map registers, compute SP/PC, and call `dwfl_getthread_frames`. It depends on libdwfl attach-state internals, libebl unwind/sample hooks (`ebl_set_initial_registers_sample`, `ebl_sample_sp_pc`, `ebl_sample_perf_regs_mapping`), and libelf section reads; risks include global unsynchronized `default_ebl` caching, TODOs about missing locking across concurrent sample calls, and `elf_memory_read`/sample memory reads relying on module/section resolution for addresses outside the captured stack window.
