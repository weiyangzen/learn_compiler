# Research: sources/bpf-next/tools/testing/selftests/net/lib/py/bpf.py

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/lib/py/bpf.py`
Small Python bpftool convenience layer: `_format_hex_bytes()` encodes signed 32-bit little-endian values, `bpf_map_set()` updates maps by name, `bpf_map_dump()` returns formatted key/value dumps, and `bpf_prog_map_ids()` resolves loaded program map IDs back to map names. It depends entirely on `utils.bpftool()` returning parsed JSON or raising command failures; integration is for higher-level XDP/BPF tests that need concise map introspection. Risks: `_format_hex_bytes()` hardcodes 4-byte signed integers, so it is only correct for matching map key/value layouts. Study note: these helpers assume bpftool’s formatted JSON schema, not raw map binary formats.
