# Research: sources/bpf-next/net/rxrpc/Kconfig

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rxrpc/Kconfig`
- Purpose: Kconfig for AF_RXRPC and related security/test/debug options.
- Important symbols/configuration: `AF_RXRPC` main tristate; optional `AF_RXRPC_IPV6`, `AF_RXRPC_INJECT_LOSS`, `AF_RXRPC_INJECT_RX_DELAY`, `AF_RXRPC_DEBUG`; security classes `RXKAD` and `RXGK`; test service `RXPERF`.
- Dependencies: selects crypto/keyring/net-udp-tunnel infrastructure; some debug knobs depend on `SYSCTL`.
- Integration role: drives the build matrix in the RxRPC Makefile and many `#ifdef`s throughout the subsystem.
- Risks: security backends are independently selectable and likely affect runtime feature availability.
- Study notes: help text explicitly says this is transport/session support, not application marshalling.
