# Research: sources/bpf-next/include/net/esp.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/esp.h`
Purpose: shared helpers and prototypes for ESP packet processing. Important symbols: `ip_esp_hdr()`, `esp_output_fill_trailer()`, `struct esp_info`, and IPv4/IPv6 ESP head/tail/input helpers. Dependencies/integration: feeds XFRM ESP output/input paths and carries per-packet padding/TFC/fragment bookkeeping. Risks/study notes: trailer generation is security-sensitive and must match padding/protocol expectations exactly; `esp_info` is a tightly coupled work struct whose fields are meaningful only if producers and consumers agree on layout semantics.
