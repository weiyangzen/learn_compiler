# Research: sources/bpf-next/tools/testing/selftests/bpf/generate_udp_fragments.py

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/generate_udp_fragments.py`
- Purpose: generates a C header containing IPv4 and IPv6 fragmented UDP packet byte arrays for defragmentation tests.
- Important symbols: shared constants (`VETH*`, ports, `MAGIC_MESSAGE`), `print_header()`, `print_frags()`, `main()`, Scapy packet construction and fragmentation, and output file `ip_check_defrag_frags.h`.
- Dependencies/integration: requires Scapy; comments note constants must stay in sync with `ip_check_defrag.c`.
- Risks/study notes: this is code generation, not runtime logic. The generated header should be regenerated after changes rather than edited manually.
