# Research: sources/bpf-next/net/dcb/Kconfig

Source group: `group-004054-db5c3c9e6e1c`
Grouped report: `Docs/researches/groups/group-004054-db5c3c9e6e1c_research.md`

## `sources/bpf-next/net/dcb/Kconfig`
- Purpose: enables the Data Center Bridging subsystem via `CONFIG_DCB`.
- Important configuration: `config DCB` is a `bool`, default `n`; help text documents PG/ETS and PFC support exposed through rtnetlink.
- Dependencies/integration: this is the feature gate for the `net/dcb` objects built below.
- Risks/study notes: no dependency clauses are visible here, so enablement policy is intentionally broad and relies on runtime driver capability checks elsewhere.
