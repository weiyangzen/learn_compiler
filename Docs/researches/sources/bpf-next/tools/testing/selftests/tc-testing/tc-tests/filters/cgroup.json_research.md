# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/cgroup.json

Source group: `group-004670-ed4ad5159000`
Grouped report: `Docs/researches/groups/group-004670-ed4ad5159000_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/cgroup.json`
- Purpose: `cgroup` classifier coverage that largely mirrors `basic.json` but swaps `classid`-driven behavior for explicit actions and `filter show` verification.
- Important fields/config: common ingress setup on `$DEV1`, `plugins.requires = nsPlugin`, and repeated use of `cmp`, `u32`, and `canid` ematches with `action drop/pass/pipe` or chained actions.
- Coverage focus: layer-specific `cmp` matches, boolean composition, `u32` grammar edge cases, CAN ID matching, replace, and delete.
- Dependencies/integration role: exercises the `cgroup` classifier’s acceptance of the same ematch language used by `basic`, plus integration with generic tc actions and dump formatting under `filter show`.
- Risks and study notes: this file shows visible copy/paste drift that weakens some assertions, including a case categorized as `drop` instead of `cgroup`, a negative `u32` case that uses `basic match` in `cmdUnderTest`, and a delete verification regex looking for `gt 8` even though setup created `gt 10`; those are good candidates to treat as research flags rather than reliable spec.
