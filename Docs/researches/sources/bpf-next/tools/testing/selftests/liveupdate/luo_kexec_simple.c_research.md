# Research: sources/bpf-next/tools/testing/selftests/liveupdate/luo_kexec_simple.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/liveupdate/luo_kexec_simple.c`
Purpose: two-stage end-to-end LUO test spanning a single kexec reboot.

Important symbols/configuration: session constants `TEST_SESSION_NAME`, `TEST_MEMFD_TOKEN`, `STATE_SESSION_NAME`, `STATE_MEMFD_TOKEN`; `run_stage_1()` creates a state session plus one test session and daemonizes; `run_stage_2()` retrieves state/test sessions, restores preserved memfd, verifies payload, then finishes both sessions.

Dependencies: `luo_test_utils.h` orchestration helpers and kselftest logging.

Integration role: minimal orchestration client showing intended LUO lifecycle across reboot: create session, preserve memfd, keep process alive, reboot, retrieve, validate, finish.

Risks: correctness depends on external reboot choreography and persistent child survival; state tracking is itself stored in LUO, so state/session corruption can mask root cause.

Study notes: `main()` delegates all staging logic to `luo_test()`, so stage detection is centralized in shared utilities.
