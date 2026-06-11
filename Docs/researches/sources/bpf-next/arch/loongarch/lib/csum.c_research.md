# Research: sources/bpf-next/arch/loongarch/lib/csum.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/lib/csum.c`
- Purpose: optimized Internet checksum implementation plus IPv6 pseudo-header checksum helper.
- Important symbols: `do_csum()` uses 64-bit accumulation and 128-bit chunk folding; `csum_ipv6_magic()` folds source/destination addresses, length, protocol, and payload checksum.
- Dependencies/integration: used by networking stack; explicitly disables KASAN instrumentation in `do_csum()` and compensates with `kasan_check_read()`.
- Risks: intentionally over-reads head/tail-adjacent bytes, so memory safety relies on alignment assumptions and the up-front KASAN check; checksum folding logic is endian-sensitive and performance-tuned.
- Study notes: the 128-bit reduction sequences emulate carry folding without exposing carry flags into GPRs.
