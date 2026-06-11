# Research: sources/bpf-next/tools/testing/selftests/liveupdate/luo_test_utils.h

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/liveupdate/luo_test_utils.h`
Purpose: public header for LUO selftest helpers.

Important symbols/configuration: `LUO_DEVICE`; `fail_exit()` macro embedding function/line and `strerror(errno)`; typedefs `luo_test_stage1_fn`, `luo_test_stage2_fn`; exported helper prototypes.

Dependencies: `linux/liveupdate.h`, `../kselftest.h`, libc `errno`/`string.h`.

Integration role: shared contract between simple/multi-session tests and utility implementation.

Risks: `fail_exit()` always prints current `errno`, so callers that fail on logical conditions without setting errno can emit misleading diagnostics.

Study notes: the API shape makes stage 1 own only `luo_fd`, while stage 2 additionally receives `state_session_fd`, reflecting detected persisted state.
