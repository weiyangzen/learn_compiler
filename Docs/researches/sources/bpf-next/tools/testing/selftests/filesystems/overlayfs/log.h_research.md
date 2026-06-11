# Research: sources/bpf-next/tools/testing/selftests/filesystems/overlayfs/log.h

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/overlayfs/log.h`
Purpose: tiny logging/result macro layer used by overlayfs tests.

Important symbols/configuration: `pr_err()` and `pr_fail()` convert messages into kselftest error/fail results and return `-1`; `pr_perror()` appends `%m`.

Dependencies: `ksft_*` logging/result functions from kselftest.

Integration role: standardizes terse error paths in small syscall-heavy tests.

Risks: macros return expressions, so caller control flow depends on understanding that `pr_*` yields `-1`.

Study notes: this file is intentionally minimal; useful when reading tests that return `pr_perror(...)` inline.
