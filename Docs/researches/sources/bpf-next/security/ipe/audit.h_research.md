# Research: sources/bpf-next/security/ipe/audit.h

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/ipe/audit.h`
- Purpose: audit API declarations for IPE.
- Important symbols: prototypes for match, policy-load, policy-activation, and enforcement-change audit hooks.
- Dependencies/config: includes `policy.h`, so the API is expressed in IPE internal policy types.
- Integration role: small interface used by evaluation, fs control nodes, and policy management code.
- Risks/study notes: no feature guards here; callers assume audit support is available because `SECURITY_IPE` itself already depends on audit.
