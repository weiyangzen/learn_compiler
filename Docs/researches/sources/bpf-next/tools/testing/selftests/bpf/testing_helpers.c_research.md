# Research: sources/bpf-next/tools/testing/selftests/bpf/testing_helpers.c

Source group: `group-004604-fe46319b0964`
Grouped report: `Docs/researches/groups/group-004604-fe46319b0964_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/testing_helpers.c`
- Purpose: shared utility implementation for parsing test selectors, loading BPF objects/programs with test flags, managing kernel modules, reading translated programs, and querying environment capabilities.
- Important symbols/config:
  - Selector parsers: `parse_num_list`, `parse_test_list`, `parse_test_list_file`.
  - Program loading helpers: `bpf_prog_test_load`, `bpf_test_load_program`, `testing_prog_flags`.
  - Module helpers: `load_module*`, `unload_module`, `load_bpf_testmod`, `unload_bpf_testmod`, `kern_sync_rcu`.
  - `get_xlated_program()` pulls post-verifier instructions out of `bpf_prog_info`.
  - `is_jit_enabled()` reads `/proc/sys/net/core/bpf_jit_enable`.
- Dependencies:
  - libbpf APIs plus local `disasm.h`, `test_progs.h`, `testing_helpers.h`.
  - Module syscalls `finit_module`, `delete_module`, `membarrier`.
- Integration role: shared substrate used by both generic harnesses and standalone tests to normalize program loading flags and environment interactions.
- Risks:
  - `parse_num_list()` uses `realloc(set, new_len)` instead of `new_len * sizeof(bool)`, which is correct only because `bool` is one byte on supported platforms; it is still a brittle assumption.
  - Module loading/unloading requires privileged environment and can affect global kernel state.
  - `bpf_prog_test_load()` assumes the first program in an object is the intended test program.
- Study notes:
  - `testing_prog_flags()` feature-probes optional program flags once and caches them.
  - `get_xlated_program()` is the key helper consumed by verifier tests checking rewrite output.
