# Research: sources/bpf-next/include/net/rpl.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/rpl.h`
- Purpose: small integration header for IPv6 RPL support.
- Important symbols: config-gated `rpl_init`/`rpl_exit` and SRH compress/decompress helpers `ipv6_rpl_srh_decompress/compress`.
- Dependencies: `linux/rpl.h`, optional `CONFIG_IPV6_RPL_LWTUNNEL`.
- Integration role: allows the IPv6 stack or lwtunnel code to hook in RPL initialization and source-routing-header compression logic.
- Risks/study notes: init/exit are silent stubs when the feature is disabled, so callers must tolerate “compiled out” behavior.
