# Research: sources/bpf-next/security/ipe/policy_parser.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/ipe/policy_parser.c`
- Purpose: parses plaintext IPE policy syntax into `ipe_parsed_policy`.
- Important symbols: `new_parsed_policy()`, comment/whitespace preprocessors, `parse_version()`, `parse_header()`, `parse_operation()`, `parse_action()`, `parse_property()`, `parse_rule()`, `validate_policy()`, `ipe_parse_policy()`, `ipe_free_parsed_policy()`.
- Dependencies/config: token matching via `linux/parser.h`; digest parsing for roothash/fsverity properties.
- Integration role: textual policy frontend for boot policy, new policy uploads, and verified PKCS7 contents.
- Risks/study notes: header order is strict (`policy_name` then `policy_version`); rules require operation/properties followed by trailing action token; defaults are validated so every op must have a table default unless a global default exists.
