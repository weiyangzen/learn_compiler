# Research: sources/bpf-next/drivers/net/ppp/Kconfig

Source group: `group-002703-3266af937140`
Grouped report: `Docs/researches/groups/group-002703-3266af937140_research.md`

## `sources/bpf-next/drivers/net/ppp/Kconfig`
Purpose: build-time feature matrix for the PPP subsystem and its protocol/channel/compression subdrivers.

Important symbols/configuration:
- Root symbol `PPP` builds `ppp_generic`.
- Optional compressors: `PPP_BSDCOMP`, `PPP_DEFLATE`, `PPP_MPPE`.
- Channel/link types: `PPP_ASYNC`, `PPP_SYNC_TTY`, `PPPOATM`, `PPPOE`, `PPTP`, `PPPOL2TP`.
- `PPP_FILTER` enables packet filtering support in generic PPP.
- `PPP_MULTILINK` gates RFC 1990 bundle logic.
- PPPOE hash table sizing is exposed via `PPPOE_HASH_BITS_*` choice and synthesized `PPPOE_HASH_BITS` int.

Dependencies:
- `PPP` selects `SLHC` for Van Jacobson TCP header compression support.
- `PPP_DEFLATE` selects zlib components.
- `PPP_MPPE` selects ARC4/SHA1 crypto helpers.
- Some subfeatures depend on `ATM`, `L2TP`, `TTY`, or `NET_IPGRE_DEMUX`.

Integration role:
- This file controls which source files in `drivers/net/ppp/` are compiled and which code paths in `ppp_generic.c` are enabled by `#ifdef CONFIG_*`.

Risks:
- Feature interactions matter: async/sync channels are separate from generic PPP, while compression modules are dynamically registered helpers.
- Help text documents userland expectations (`pppd`, RP-PPPoE, PPTP plugins); the kernel side alone is not sufficient.

Study notes:
- For repository subset A, `CONFIG_PPP_FILTER` and `CONFIG_PPP_MULTILINK` materially change `ppp_generic.c` structure and code size.
- `PPP_BSDCOMP` help text still reflects module-oriented deployment even though build rule is tristate.
