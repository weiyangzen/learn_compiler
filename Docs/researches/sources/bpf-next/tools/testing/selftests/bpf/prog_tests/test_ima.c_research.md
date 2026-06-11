# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_ima.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_ima.c`
- Purpose: end-to-end IMA helper test covering inode hash, file hash, fresh vs stale digests, kernel_read_file hooks, and deny behavior.
- Key symbols: `_run_measured_process()` drives `./ima_setup.sh`; ring buffer callback `process_sample()` stores up to `MAX_SAMPLES` hashes; `test_init()` resets BPF feature toggles in `ima__bss`.
- Execution path: loads/attaches `ima`, creates a temp measured directory, runs six staged scenarios, polls `ring_buffer__consume()`, and compares sample counts/hash relationships, including the kernel-version-dependent stale-digest branch in Test #3.
- Dependencies/integration: relies on `ima.skel.h`, a ringbuf map, external `ima_setup.sh`, child process exec/fork, and BPF globals like `monitored_pid`, `use_ima_file_hash`, `enable_bprm_creds_for_exec`, `enable_kernel_read_file`, `test_deny`.
- Risks/study notes: test behavior intentionally varies with kernel commit state for IMA freshness semantics; sample ordering is assumed; cleanup is shell-script based.
