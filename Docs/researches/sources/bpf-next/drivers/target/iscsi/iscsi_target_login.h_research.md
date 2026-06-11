# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_login.h

Source group: `group-003354-ca9ac30ef829`
Grouped report: `Docs/researches/groups/group-003354-ca9ac30ef829_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_login.h`
- Purpose: declares login/socket/session-establishment entry points.
- Important symbols: session reinstatement checks, NP setup/accept, login RX/TX helpers, kthread startup, post-login handoff, and accept-loop thread entry.
- Dependencies: opaque login/NP/connection types and `bool`.
- Integration role: interface between transport code, negotiation code, and the login-thread implementation.
- Risks: the header hides that some functions consume or free `conn` on failure, so lifecycle expectations come from implementation.
- Study notes: use it as a map of login phases rather than a self-sufficient contract.
