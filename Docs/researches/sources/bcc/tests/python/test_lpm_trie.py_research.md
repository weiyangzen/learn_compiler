# Research: sources/bcc/tests/python/test_lpm_trie.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_lpm_trie.py`
- Purpose: validates `BPF_LPM_TRIE` behavior for IPv4 and IPv6 longest-prefix matching.
- Important symbols/configuration: Python `KeyV4` / `KeyV6` mirror map key layout with leading `prefixlen`; test programs define `struct key_v4/key_v6` and insert overlapping prefixes.
- Dependencies: `bcc.BPF`, `ctypes`, `netaddr.IPAddress`, kernel >= 4.11.
- Integration role: checks both map declaration support and correct Python key marshaling for trie lookups.
- Risks: IPv6 key representation uses `c_ushort * 8`, matching `IPAddress.words`; endianness/layout assumptions matter.
- Study notes: the tests clearly show lookup semantics: query keys use full-length prefixes, stored keys use prefix lengths to select the best match.
