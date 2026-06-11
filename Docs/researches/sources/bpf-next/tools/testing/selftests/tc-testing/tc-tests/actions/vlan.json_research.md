# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/vlan.json

Source group: `group-004670-ed4ad5159000`
Grouped report: `Docs/researches/groups/group-004670-ed4ad5159000_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/vlan.json`
- Purpose: selftest matrix for `tc action vlan`, covering `pop`, `push`, `modify`, replace/delete/flush, cookies, batching, and action-control opcodes.
- Important fields/config: uniform tc-testing JSON schema with `plugins.requires = nsPlugin`; commands exercise opcode verbs (`pipe`, `pass`, `drop`, `reclassify`, `continue`, `jump`, `trap`) plus VLAN attributes `id`, `protocol`, `priority`, `index`, `cookie`, and `no_percpu`.
- Coverage focus: protocol validation (`802.1Q`, `802.1AD`), VLAN ID and PCP bounds, index bounds, invalid modes/protocols, replace semantics, and multi-action batch operations built with inline `bash -c` loops for 32-object add/delete runs.
- Dependencies/integration role: integrates tc action parsing with kernel action storage/dump formatting; batch cases specifically probe multi-action transaction parsing via `$TC actions add`/`del` with repeated `action vlan ...` fragments.
- Risks and study notes: two successful `modify` tests (`ba5b`, `6812`) use `matchCount: "0"`, which reads like an expected-mismatch sentinel or stale regex rather than a normal positive assertion; batch cases depend on shell quoting and `seq`; teardown is omitted in several negative cases, so cleanup relies on namespace isolation.
