# Research: sources/bpf-next/lib/net_utils.c

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/net_utils.c`
- Purpose: parse colon-delimited Ethernet MAC strings into binary form.
- Important symbols/configuration: exported `mac_pton(const char *s, u8 *mac)` requires `MAC_ADDR_STR_LEN`, validates hex digits and separators, and only writes output after full validation.
- Dependencies: string helpers, ctype, `hex_to_bin`, Ethernet constants.
- Integration role: small shared parser utility for network-facing code.
- Risks/study notes: expects exact canonical `xx:xx:xx:xx:xx:xx` formatting; rejects shorter strings early via `strnlen`.
