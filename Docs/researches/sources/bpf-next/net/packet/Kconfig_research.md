# Research: sources/bpf-next/net/packet/Kconfig

Source group: `group-004121-ab47a604427d`
Grouped report: `Docs/researches/groups/group-004121-ab47a604427d_research.md`

## `sources/bpf-next/net/packet/Kconfig`
- Purpose: defines kernel config toggles for AF_PACKET support and its diagnostic interface.
- Important symbols/configuration: `config PACKET` (`tristate`, module name `af_packet`), `config PACKET_DIAG` (`depends on PACKET`, module name from Makefile is `af_packet_diag`).
- Dependencies: `PACKET_DIAG` is only available when `PACKET` is enabled.
- Integration role: build-time enablement for raw packet sockets, which matter operationally because OVS receive hooks explicitly mention coexistence with observers like `tcpdump`/`AF_PACKET`.
- Risks: disabling `PACKET` removes packet-socket tooling visibility; `PACKET_DIAG` is optional and defaults off.
- Study notes: help text explicitly frames `PACKET` as required for tools that talk directly to netdevices.
