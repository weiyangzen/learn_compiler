# Research: sources/bpf-next/tools/testing/selftests/livepatch/test_klp-call_getpid.c

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/test_klp-call_getpid.c`
- Purpose: userspace load generator repeatedly invoking `SYS_getpid` until signaled.
- Key symbols: `stop`, `sig_int`, `hup_handler`, `int_handler`, and loop counter printed only on SIGINT.
- Dependencies: raw `syscall(SYS_getpid)`, simple signal handlers.
- Integration role: hammer process used by `test-syscall.sh` to keep target tasks crossing the patched syscall path.
- Risks/study notes: intentionally minimal; no synchronization beyond signals.
