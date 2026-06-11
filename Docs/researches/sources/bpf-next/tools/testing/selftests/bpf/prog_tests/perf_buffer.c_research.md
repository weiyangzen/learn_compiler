# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/perf_buffer.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/perf_buffer.c`
- Purpose: exercises libbpf `perf_buffer` plumbing across all online CPUs, verifying per-CPU delivery, polling, buffer enumeration, and manual consumption.
- Key symbols/config: `on_sample()` marks seen CPUs, `trigger_on_cpu()` sets thread affinity and triggers the kprobe path, `serial_test_perf_buffer()` loads `test_perf_buffer` and uses `perf_buffer__new/poll/consume_buffer`.
- Dependencies/integration: `test_perf_buffer.skel.h`, `parse_cpu_mask_file()`, `libbpf_num_possible_cpus()`, perf-buffer map `perf_buf_map`, and a PID filter map `my_pid_map`.
- Risks/study notes: ASan is disabled on the sample callback due to mmap-backed data; behavior depends on CPU online mask accuracy and affinity support, and the test assumes distinct per-CPU buffer FDs.
