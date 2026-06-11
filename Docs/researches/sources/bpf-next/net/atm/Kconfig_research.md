# Research: sources/bpf-next/net/atm/Kconfig

Source group: `group-004025-3a2e0dc39bef`
Grouped report: `Docs/researches/groups/group-004025-3a2e0dc39bef_research.md`

## `sources/bpf-next/net/atm/Kconfig`
Purpose: configuration entry for ATM networking and bridged RFC2684 support.

Important symbols/configuration:
- `config ATM` enables the ATM subsystem.
- `config ATM_BR2684` enables Ethernet-over-ATM bridging/routed RFC1483/2684 support; depends on `ATM && INET`.
- `config ATM_BR2684_IPFILTER` enables per-VC IP filtering as an experimental option.

Dependencies/integration:
- Included from `net/Kconfig`.
- Drives `net/atm/Makefile` object selection.

Risks:
- `ATM_BR2684_IPFILTER` is explicitly labeled experimental.

Study notes:
- Relevant for understanding why `br2684.c` has optional IP filter code and why it depends on IP support.
