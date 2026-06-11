# Research: sources/bpf-next/include/uapi/linux/kcov.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/kcov.h`
Purpose: coverage-guided fuzzing UAPI for KCOV. Important symbols: `struct kcov_remote_arg`, ioctls `KCOV_INIT_TRACE/ENABLE/DISABLE/REMOTE_ENABLE`, modes `KCOV_TRACE_PC/CMP`, comparison encoding macros, and remote-handle helpers/constants. Dependencies/integration: only fixed-width types; used by syzkaller/fuzzers and kernel subsystems instrumented for per-task or remote coverage. Risks/study notes: buffer sizes are in words, remote handles pack subsystem and instance bits, and backward compatibility is encoded in `KCOV_TRACE_PC == 0`.
