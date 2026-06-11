# Research: sources/bpf-next/drivers/nvmem/layouts/sl28vpd.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/layouts/sl28vpd.c`
Purpose: fixed-format parser for Kontron SL28 VPD data.

Important symbols: packed `sl28vpd_v1` structure, `sl28vpd_v1_check_crc()` using CRC8 polynomial `0x07`, static cell table for `serial-number` and `base-mac-address`, and `sl28vpd_mac_address_pp()` for indexed MAC derivation.

Dependencies/integration: layout driver reading from generic NVMEM, validating magic/version/CRC, then adding known cells.

Risks/study notes: only version `1` is supported. MAC post-processing rejects invalid base addresses. Since cells are static, malformed data causes outright failure rather than partial parsing.
