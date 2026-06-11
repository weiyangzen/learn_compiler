# Research: sources/bpf-next/include/net/ife.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/ife.h`
- Purpose: metadata encode/decode API for IFE (in-band flow export) packets.
- Important symbols: `ife_encode()`, `ife_decode()`, TLV encode/decode/iteration helpers.
- Dependencies/integration: feature-gated by `CONFIG_NET_IFE`; disabled builds get NULL/zero stubs.
- Risks/study notes: callers must tolerate feature-off stubs; TLV helpers operate on raw buffer pointers, so bounds checking belongs in implementation/callers.
