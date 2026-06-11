# Research: sources/bpf-next/tools/testing/selftests/clone3/clone3_set_tid.c

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/clone3/clone3_set_tid.c`
Purpose: exhaustive `CLONE_SET_TID` behavioral test across invalid sizes, invalid TIDs, reused PIDs, nested PID namespaces, and visible `NSpid` mappings. Important symbols: `call_clone3_set_tid()`, `test_clone3_set_tid()`, global sync pipes `pipe_1/pipe_2`, and many root-only cases after the initial non-root-compatible checks. Dependencies: `clone3_selftests.h`, `/proc/sys/kernel/pid_max`, `/proc/<pid>/status`, `unshare(CLONE_NEWPID)`, and root for most namespace/PID assignment cases. Integration role: high-value ABI/security test for explicit PID assignment rules and namespace depth behavior. Risks: assumes execution in host PID namespace for several expectations; line parsing of `NSpid:` assumes exactly three namespace levels in the final scenario; uses shared global kselftest counters in the forked nested test block. Study notes: the pipe synchronization is only for the case where the parent needs the child alive long enough to inspect `/proc/<pid>/status`.
