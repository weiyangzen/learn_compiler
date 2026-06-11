# Research: sources/bpf-next/include/linux/sunrpc/xdrgen/_builtins.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/xdrgen/_builtins.h`
Purpose: generated primitive XDR encode/decode helpers used by xdrgen-produced protocol code. Important symbols/config: `xdrgen_decode_*`/`xdrgen_encode_*` for void, bool, short/int/long/hyper, `string`, and `opaque`, with explicit comments about de facto 16-bit short wire behavior. Dependencies/integration: thin wrappers over `xdr_stream` APIs plus types from `_defs.h`. Risks/study notes: these helpers trust caller-supplied maximum lengths; short-type behavior is intentionally non-standard but widely implemented, so compatibility depends on preserving these casts.
