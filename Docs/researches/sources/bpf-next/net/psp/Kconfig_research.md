# Research: sources/bpf-next/net/psp/Kconfig

Source group: `group-004122-11dc7a67c733`
Grouped report: `Docs/researches/groups/group-004122-11dc7a67c733_research.md`

## `sources/bpf-next/net/psp/Kconfig`
Purpose: build-time enablement for the PSP Security Protocol.

Important symbols/configuration:
- `config INET_PSP` is `bool`, depends on `INET`.
- Selects `SKB_DECRYPTED`, `SKB_EXTENSIONS`, and `SOCK_VALIDATE_XMIT`.
- Help text points to the external PSP architecture spec.

Dependencies:
- Requires the IPv4/IPv6 stack via `INET`.

Integration role:
- Gates all PSP support and prerequisite skb/socket facilities.

Risks:
- None in code terms; configuration is security-feature enabling.

Study notes:
- The selected symbols hint that PSP integrates with skb metadata extensions and validated transmit paths.
