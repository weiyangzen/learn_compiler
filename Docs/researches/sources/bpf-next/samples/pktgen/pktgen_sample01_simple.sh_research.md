# Research: sources/bpf-next/samples/pktgen/pktgen_sample01_simple.sh

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/pktgen/pktgen_sample01_simple.sh`
- Purpose / key symbols: single-thread, single-interface pktgen launcher; sources `functions.sh` and `parameters.sh`, requires `-i` via `$DEV` and explicitly requires `-m` via `$DST_MAC`; sets defaults for `DEST_IP`, `CLONE_SKB`, `COUNT`, random UDP source-port range `9-109`, then programs `/proc/net/pktgen` through `pg_ctrl`, `pg_thread`, and `pg_set`.
- Dependencies / integration / risks / study notes: integrates as a thin policy layer over shared pktgen helper scripts and the kernel pktgen control files; supports optional `DST_PORT`, `UDP_CSUM`, IPv6 through `${IP6}`, and append mode; risk is mostly operational: hard reset when not appending, silent dependence on helper parsing/validation functions, and randomness settings (`UDPSRC_RND`, optional `UDPDST_RND`) materially change traffic shape.
