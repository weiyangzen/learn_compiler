# Research: sources/bpf-next/certs/check-blacklist-hashes.awk

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/certs/check-blacklist-hashes.awk`
Pre-build validator for `CONFIG_SYSTEM_BLACKLIST_HASH_LIST`: it treats the input as comma-separated quoted strings and enforces the `tbs|bin` prefix, lowercase hex encoding, max length 128, and even digit count. It integrates directly with the `Makefile` generation rule; risks are intentionally strict regex parsing and the assumption that commas only delimit entries.
