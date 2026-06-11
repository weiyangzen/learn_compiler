# Research: sources/bpftrace/src/pcap_writer.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/pcap_writer.h`
Purpose: declares the thin packet-capture writer abstraction and forward-declares pcap types to avoid a hard header dependency in consumers. Important symbols: `PCAPwriter`, `open`, `close`, `write`, and private raw handles `pd_`/`pdumper_`. Dependencies: only `<cstdint>` and `<string>` at the header level. Integration: keeps libpcap details localized to the implementation while exposing a simple sink-like API. Risks/study notes: members are uninitialized until `open()` runs, so callers must follow the intended lifecycle.
