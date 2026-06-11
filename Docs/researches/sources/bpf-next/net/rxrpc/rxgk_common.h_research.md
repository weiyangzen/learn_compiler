# Research: sources/bpf-next/net/rxrpc/rxgk_common.h

Source group: `group-004127-6ea2adb55e9c`
Grouped report: `Docs/researches/groups/group-004127-6ea2adb55e9c_research.md`

## `sources/bpf-next/net/rxrpc/rxgk_common.h`
- Purpose: shared RxGK declarations. It defines `struct rxgk_context`, XDR rounding helpers, and inline skb decrypt/MIC-verify wrappers that translate crypto-library failures into RxGK error codes while updating secure-region offsets and lengths.
- Integration/risk/study: included by the RxGK core, app, and KDF files. The fixed 16-entry scatterlist scratch arrays and coarse error-code collapsing are practical constraints worth remembering when debugging fragmented skbs or protocol abort reasons.
