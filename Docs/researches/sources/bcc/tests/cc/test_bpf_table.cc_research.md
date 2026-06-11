# Research: sources/bcc/tests/cc/test_bpf_table.cc

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/cc/test_bpf_table.cc`
- Purpose: broader C++ table API coverage, including stringly-typed `BPFTable`, typed hash tables, stack trace tables, and build-id stack tables.
- Important symbols/config: `ebpf::bpf_module_rw_engine_enabled()` controls test tagging; tests use `get_table`, `update_value/get_value/remove_value`, `clear_table_non_atomic`, `attach_kprobe`, `get_stack_table`, `get_stackbuildid_table`, `add_module`.
- Dependencies: syscall probing via `getuid`, kernel guards for percpu (`>=4.6`) and build-id stack traces (`>=4.17`).
- Integration role: checks table lifetime behavior after `BPF` destruction, stack-symbol resolution, and module registration for user-space symbolization.
- Risks/study notes: symbol matching uses substring checks (`sys_getuid`, `getuid`) and distro-specific libc paths; stack-table tests are environment-sensitive and privileged.
