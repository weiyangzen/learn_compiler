# Research: sources/bpf-next/tools/testing/selftests/arm64/gcs/gcs-stress.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/gcs/gcs-stress.c`
- Purpose: multi-child stress harness for GCS worker threads.
- Important symbols/config: `child_data`, `start_thread()`, `startup_pipe`, `epoll` loop, timeout handling, `child_tickle()` sends `SIGUSR1`.
- Dependencies: `gcs-stress-thread` binary, HWCAP_GCS, `epoll`, `fork/exec`, `kselftest`.
- Integration role: top-level concurrency/stress runner for GCS context switching.
- Risks/study notes: counts timeout in 100 ms quanta after all children have emitted startup output; error handling tracks both exit code and signal, which is important for diagnosing GCS faults.
