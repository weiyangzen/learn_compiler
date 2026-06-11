# Research: sources/bpf-next/net/tipc/Kconfig

Source group: `group-004148-9dff20af0bc8`
Grouped report: `Docs/researches/groups/group-004148-9dff20af0bc8_research.md`

## `sources/bpf-next/net/tipc/Kconfig`
- Purpose: top-level TIPC feature selection and optional media/crypto/diag feature flags.
- Configuration: `TIPC` is tristate and depends on `INET`; optional `TIPC_MEDIA_IB`, `TIPC_MEDIA_UDP` (default `y`, selects `NET_UDP_TUNNEL`), `TIPC_CRYPTO` (default `y`, selects AES/GCM crypto pieces), and `TIPC_DIAG` (default `y`).
- Integration role: controls which media backends and auxiliary interfaces are compiled into the TIPC stack.
- Risks/study notes: defaults mean UDP media and crypto are expected in common builds; code paths in later files are often `#ifdef CONFIG_TIPC_MEDIA_UDP` / `CONFIG_TIPC_CRYPTO` sensitive.
