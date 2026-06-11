# Research: sources/bpf-next/tools/testing/selftests/bpf/urandom_read.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/urandom_read.c`
- Purpose: executable test fixture that reads `/dev/urandom` and triggers a mix of executable-local and shared-library USDT probes, including semaphore and versioned-symbol cases.
- Important symbols/config: declares external probe functions from `urandom_read_aux.c` and shared libs, versioned API aliases via `COMPAT_VERSION`, defines `urand_read_with_sema_semaphore` in `.probes`, and loops in `urandom_read()`. `main()` optionally reports PID repeatedly until parent closes stdout, synchronized through `SIGPIPE`.
- Dependencies/integration: uses SystemTap `sdt.h`, libbpf internal symbol-version macros, shared libraries `urandom_read_lib1/2`, `/dev/urandom`, and signal handling. It is clearly designed for tracing harnesses that need a live PID before attaching.
- Risks: probe sequencing and version-symbol expectations depend on linker/version-script behavior outside this snippet. The PID handshake closes stdout intentionally, so any harness must tolerate broken-pipe signaling.
- Study notes: good entry point for selftests covering USDT in main binary vs shared libs and symbol-version attach logic.
