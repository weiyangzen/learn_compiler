# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/pedit.json

Source group: `group-004669-1cb26ced2a91`
Grouped report: `Docs/researches/groups/group-004669-1cb26ced2a91_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/pedit.json`
- Purpose: extensive parser/encoding coverage for `pedit`, including raw offset-based edits and layered protocol-field edits.
- Important configuration: categories distinguish `raw_op` and `layered_op`; verification commonly greps `key` lines, so tests target the internal key decomposition rendered by tc. Both `pedit` and `pedit ex` forms appear.
- Coverage highlights: raw `munge offset` on `u8/u16/u32`, alignment failures, negative offsets, `set/add/clear/invert/preserve/retain`, `at ... offmask shift`, multi-key packing rules, and mixed raw/layered sequences. Layered coverage spans Ethernet, IPv4, IPv6, TCP, UDP, and beyond-IP fields like ports, ICMP, flags, traffic class, flow label, payload length, etc.
- Dependencies/integration role: this file is effectively the visible spec for tc’s pedit frontend-to-key translation, validating how high-level field names become encoded offsets, values, and masks in action dumps.
- Risks: extremely format-sensitive regexes couple to byte-order presentation, key ordering, offset labels like `ipv4+8` vs bare numeric offsets, and mask semantics; failures may stem from harmless pretty-printer changes rather than real behavioral regressions.
- Study notes: the main thing to learn here is encoding strategy: layered edits are lowered into one or more 32-bit key operations with masks representing preserved bits; several invalid cases document range/alignment limits better than prose would.
