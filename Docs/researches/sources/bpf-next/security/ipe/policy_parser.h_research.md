# Research: sources/bpf-next/security/ipe/policy_parser.h

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/ipe/policy_parser.h`
- Purpose: parser API declarations.
- Important symbols: `ipe_parse_policy()` and `ipe_free_parsed_policy()`.
- Dependencies/config: implicitly depends on `struct ipe_policy` / `struct ipe_parsed_policy` definitions from included translation units.
- Integration role: minimal interface used by policy lifecycle code.
- Risks/study notes: header does not include `policy.h` itself, so include ordering matters in users.
