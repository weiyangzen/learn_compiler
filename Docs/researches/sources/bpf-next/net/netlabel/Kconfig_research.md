# Research: sources/bpf-next/net/netlabel/Kconfig

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netlabel/Kconfig`
- Purpose: declares `CONFIG_NETLABEL`, gating the NetLabel subsystem behind `SECURITY`.
- Key symbols/config: `select CRC_CCITT if IPV6`; help text describes explicit packet labeling protocols like CIPSO/RIPSO and points to external tooling.
- Dependencies/integration: subsystem is optional and defaults to `n`.
- Risks/study notes: IPv6 support implicitly pulls `CRC_CCITT`; no other policy is visible here.
