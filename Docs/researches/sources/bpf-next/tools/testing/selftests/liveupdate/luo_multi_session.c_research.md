# Research: sources/bpf-next/tools/testing/selftests/liveupdate/luo_multi_session.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/liveupdate/luo_multi_session.c`
Purpose: multi-session kexec test covering empty sessions and sessions with multiple preserved files.

Important symbols/configuration: four named sessions (`SESSION_EMPTY_*`, `SESSION_FILES_*`), three memfd tokens/data constants, state session `kexec_multi_state`; stage 1 creates/populates sessions, stage 2 retrieves all sessions and validates expected preserved data.

Dependencies: shared LUO test utilities and kernel liveupdate ABI via those wrappers.

Integration role: exercises LUO session isolation and retrieval of multiple named sessions after reboot, including empty-session handling.

Risks: empty sessions are only checked for retrievability/finish, not contents; test assumes all session names stay unique and globally recoverable across reboot.

Study notes: good reference for expected user-facing LUO workflow when multiple sessions coexist concurrently.
