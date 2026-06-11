# Research: sources/binutils-gdb/gdb/linux-tdep.c

Source group: `group-000325-e4fda0afd030`
Grouped report: `Docs/researches/groups/group-000325-e4fda0afd030_research.md`

## `sources/binutils-gdb/gdb/linux-tdep.c`
- Purpose: architecture-independent GNU/Linux support layer for GDB. It wires Linux-specific `gdbarch` hooks, parses `/proc`, decides which mappings go into `gcore`, reads Linux core-file notes, reconstructs execution context from cores, manages displaced stepping buffers, and translates Linux signal numbers.
- Important symbols/config:
  - Core dump policy: `filter_flag`, `use_coredump_filter`, `dump_excluded_mappings`, `dump_mapping_p`, `dump_note_entry_p`.
  - `/proc` parsing: `mapping`, `smaps_vmflags`, `smaps_data`, `read_mapping`, `decode_vmflags`, `parse_smaps_data`, `mapping_is_anonymous_p`.
  - Per-arch/per-inferior caches: `linux_gdbarch_data`, `linux_info`, registry keys `linux_gdbarch_data_handle` and `linux_inferior_data`.
  - Core-note/corefile logic: `linux_read_core_file_mappings`, `linux_core_info_proc`, `linux_core_xfer_siginfo`, `linux_make_mappings_corefile_notes`, `linux_make_corefile_notes`, `linux_corefile_parse_exec_context`.
  - ABI/runtime hooks: `linux_get_siginfo_type`, `linux_vsyscall_range`, `linux_infcall_mmap`, `linux_infcall_munmap`, displaced-step helpers, `linux_get_hwcap`, `linux_get_hwcap2`, `linux_address_in_memtag_page`, `linux_address_in_shadow_stack_mem_range`, `linux_init_abi`.
- Dependencies/integration:
  - Heavy integration with GDB target/core subsystems: `target_*`, `bfd`, ELF note helpers, `gcore`, `solib-svr4`, observers, `inferior`/`thread` registries, memtag support.
  - Linux ABI knowledge comes from auxv keys, `/proc/<pid>/{maps,smaps,status,stat,...}`, ELF `NT_FILE`, `NT_SIGINFO`, and build-id extraction from BFD sections.
  - `linux_init_abi` is the entry point that installs all Linux-default hooks onto a `gdbarch`.
- Risks:
  - Many behaviors are heuristic by necessity: anonymous mapping detection (`"(deleted)"`, `/dev/zero`, SYSV names), private/shared inference without `VmFlags`, and stack reconstruction from core auxv/stack layout.
  - `/proc` parsing mutates buffers with `strtok_r`; callers must own mutable buffers.
  - Some assumptions are explicitly architecture/ABI-sensitive: downward-growing stack, pointer size, breakpoint spacing near `AT_ENTRY`, `mmap64` availability, Linux signal numbering.
  - Core parsing tolerates malformed notes with warnings, but partial recovery may hide missing mapping fidelity.
- Study notes:
  - The file splits cleanly into themes: type synthesis (`siginfo`), `/proc` inspection, corefile mapping/note handling, execution-context recovery, memory-region selection for `gcore`, and ABI hook registration.
  - The most consequential logic for correctness is `dump_mapping_p` plus `parse_smaps_data`; for core loading, `linux_read_core_file_mappings` and `linux_corefile_parse_exec_context` are the key flows.
