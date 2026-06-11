# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/tunnel_key.json

Source group: `group-004670-ed4ad5159000`
Grouped report: `Docs/researches/groups/group-004670-ed4ad5159000_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/tunnel_key.json`
- Purpose: declarative `tc action tunnel_key` coverage for add/replace/delete/list/flush flows, mostly exercising CLI parsing and dump formatting for `set` and `unset`.
- Important fields/config: every case uses the tc-testing schema (`id`, `name`, `category`, `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern`, `matchCount`, `teardown`); `plugins.requires` is consistently `nsPlugin`; one case gates on `dependsOn` by grepping `tunnel_key help` for `nofrag`.
- Coverage focus: mandatory `src_ip`/`dst_ip`, optional `dst_port`, `cookie`, `csum`/`nocsum`, `continue`/`pass`/`jump`/`goto chain`, `no_percpu`, `nofrag`, index/id numeric bounds, and Geneve option serialization/validation (`geneve_opts` with class/type/data length checks).
- Dependencies/integration role: depends on `$TC` plus a namespace-capable harness; verifies integration between tc userspace parsing, action persistence/index lookup, and tc’s text dump normalization (`key_id`, `geneve_opt[s]?`, optional `jumps`, control verbs).
- Risks and study notes: output matching is regex-fragile because dumps normalize names (`id` vs `key_id`) and may reorder tokens; there are visible inconsistencies worth checking during study, including `"$TC action flush action tunnel_key"` in the `nofrag` setup and delete/setup cases that create `set` actions without an explicit `id` even though earlier cases treat `id` as mandatory.
