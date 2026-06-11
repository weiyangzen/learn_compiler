# Research: sources/bpf-next/net/ipv6/rpl.c

Source group: `group-004082-39670a9bd71d`
Grouped report: `Docs/researches/groups/group-004082-39670a9bd71d_research.md`

## `sources/bpf-next/net/ipv6/rpl.c`
- Purpose: pure RPL source-routing header compression/decompression helpers for IPv6 addresses.
- Important symbols/config: `ipv6_rpl_srh_decompress`, `ipv6_rpl_srh_compress`, `ipv6_rpl_srh_calc_cmpri`, `ipv6_rpl_srh_calc_cmpre`, plus small helpers for prefix-tail copy and segment-data positioning. Compression works by sharing a common prefix with `daddr` and storing only suffix bytes.
- Dependencies: `struct ipv6_rpl_sr_hdr` and IPv6 address layout from `<net/rpl.h>`/`<net/ipv6.h>`. No routing or skb logic here; this is buffer-format manipulation only.
- Integration role: supplies the format conversion primitives used by RPL tunnel code to move between expanded segment-address arrays and compressed wire representation.
- Risks: callers must provide a valid `n`, destination prefix basis, and enough backing memory for input/output headers; this file does no explicit bounds validation. Compression quality depends entirely on shared-prefix scans against `daddr`.
- Study notes: `cmpri` applies to the first `n` segments, `cmpre` to the last one. `hdrlen`/`pad` computation in `ipv6_rpl_srh_compress` is the key ABI-visible detail.
