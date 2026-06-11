# Research: sources/bpf-next/tools/testing/selftests/firmware/fw_namespace.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/firmware/fw_namespace.c`
Purpose: compiled test for the invariant that firmware loading resolves from PID 1’s mount namespace rather than the requester’s private mount namespace.

Important symbols/configuration: `setup_fw()` writes a test payload into `/lib/firmware`; `test_fw_in_ns()` forks, lets the child `unshare(CLONE_NEWNS)`, selectively hides/unhides `/lib/firmware`, then triggers a firmware request via a supplied sysfs path. Main runs positive and negative cases.

Dependencies: mount namespace APIs, writable `/lib/firmware`, test_firmware trigger sysfs path supplied by caller.

Integration role: provides namespace behavior coverage that is awkward to express in shell alone.

Risks: assumes it can mount tmpfs on `/lib/firmware` and that parent namespace approximates PID 1’s filesystem view closely enough for the test. Cleanup is manual and failure paths call `die()`.

Study notes: the negative case blocks firmware only in the parent namespace and unblocks it in the child, expecting the request still to fail because kernel lookup is anchored to PID 1’s namespace.
