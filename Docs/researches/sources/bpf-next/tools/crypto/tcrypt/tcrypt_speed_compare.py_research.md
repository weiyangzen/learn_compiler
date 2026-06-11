# Research: sources/bpf-next/tools/crypto/tcrypt/tcrypt_speed_compare.py

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/crypto/tcrypt/tcrypt_speed_compare.py`
- Purpose: compares two `tcrypt` speed-test logs and prints per-case and aggregate deltas.
- Important symbols: `parse_title()`, `parse_item()`, `parse()`, `merge()`, `format()`.
- Dependencies/integration: pure Python log parser; meant to sit after kernel-module benchmark workflows described in the docstring.
- Risks/study notes: merge assumes base/new logs have identical algorithm/op ordering and item counts. Output mixes per-row percentage changes with a simple average and a total-difference metric, so interpretation should be cautious.
