# Research: sources/bpf-next/tools/net/ynl/tests/devlink.c

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/tests/devlink.c`
- Purpose: kselftest exercising generated devlink YNL client code for dump and info-get flows.
- Important symbols: fixture `devlink`, `devlink_get_dump()`, `devlink_info_get_req_alloc()`, generated setters for `bus_name` / `dev_name`, and `_len` / `_count` presence metadata from generated structs.
- Dependencies: `ynl.h`, `kselftest_harness.h`, generated `devlink-user.h`.
- Integration role: validates that generated request allocation/setter helpers, dump iteration, reply parsing, and free helpers all work against a live devlink family.
- Risks/study notes: assumes dump may be empty and explicitly skips; only spot-checks selected reply fields, so malformed optional attrs outside those fields could go unnoticed.
