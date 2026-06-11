# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/unpriv_bpf_disabled.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/unpriv_bpf_disabled.c`
- Purpose: tests kernel behavior when `unprivileged_bpf_disabled` is enabled, separating still-allowed interactions with already-pinned/attached objects from operations that must fail without privilege.
- Important symbols: `test_unpriv_bpf_disabled_positive()`, `test_unpriv_bpf_disabled_negative()`, `process_ringbuf()`, `process_perfbuf()`, `ALL_CAPS`, `PINPATH`, and `NUM_MAPS`.
- Dependencies: `test_unpriv_bpf_disabled.skel.h`, capability helpers, sysctl helpers, perf/ring buffer APIs, BTF APIs, perf event syscalls.
- Integration role: broad policy regression for unprivileged users after privileged setup has created maps, links, perf buffers, and pinned objects.
- Risks: modifies global sysctls and requires cleanup. Test meaning depends on the kernel distinction between “use existing object” and “create/query privileged object”.
- Study notes: the positive path runs after privileged setup/attach, then drops effective caps; the negative path probes the syscall surface expected to return `-EPERM`.
