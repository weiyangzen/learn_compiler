# Research: sources/bpf-next/net/smc/smc_inet.h

Source group: `group-004141-c6b5e113566b`
Grouped report: `Docs/researches/groups/group-004141-c6b5e113566b_research.md`

## `sources/bpf-next/net/smc/smc_inet.h`
Purpose: small public init/exit header for `IPPROTO_SMC` socket registration.

Important symbols/config:
- `smc_inet_init()`
- `smc_inet_exit()`

Dependencies/integration:
- Consumed by subsystem/module init code; no transport details here.

Risks:
- None beyond init ordering.

Study notes:
- Pure registration shim.
