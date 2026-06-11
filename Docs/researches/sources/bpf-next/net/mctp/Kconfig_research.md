# Research: sources/bpf-next/net/mctp/Kconfig

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mctp/Kconfig`
- Purpose: build-time feature switches for MCTP core, optional flow support, and KUnit tests.
- Important symbols: `MCTP`, `MCTP_TEST`, `MCTP_FLOWS`.
- Dependencies: `NET`; tests require `MCTP=y` and `KUNIT=y`; flows select `SKB_EXTENSIONS`.
- Integration role: gates compilation of core protocol and optional skb-extension-based flow tracking used in routing code/tests.
- Risks: `MCTP_TEST` only builds when MCTP is built-in, not module; `MCTP_FLOWS` is hidden and test-selected.
- Study notes: flow support is optional in code via `#ifdef CONFIG_MCTP_FLOWS`.
