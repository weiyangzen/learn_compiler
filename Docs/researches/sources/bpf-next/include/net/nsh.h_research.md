# Research: sources/bpf-next/include/net/nsh.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/nsh.h`
- Purpose: in-kernel definition of the Network Service Header format plus small helpers for parsing/building NSH in skbuffs.
- Important symbols: `struct nshhdr`, `struct nsh_md1_ctx`, `struct nsh_md2_tlv`, masks/shifts for version/flags/TTL/length/SPI/SI, `nsh_hdr()`, `nsh_hdr_len()`, getters/setters, and `nsh_push`/`nsh_pop`.
- Dependencies: `sk_buff` network header access, byte-order helpers implied by bit operations.
- Integration role: used by encapsulation/decapsulation paths implementing service function chaining.
- Risks/study notes: the header mixes RFC-like documentation with implementation constants; `NSH_M_EXP1/2` are declared as `0xFE/0xFF` even though `MD Type` field comments earlier discuss `0xF` for experimentation, so readers should distinguish MD Type vs next-protocol registries carefully.
