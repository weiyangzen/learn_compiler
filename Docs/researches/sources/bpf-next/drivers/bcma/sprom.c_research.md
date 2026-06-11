# Research: sources/bpf-next/drivers/bcma/sprom.c

Source group: `group-001059-fbe6b016ecc4`
Grouped report: `Docs/researches/groups/group-001059-fbe6b016ecc4_research.md`

## `sources/bpf-next/drivers/bcma/sprom.c`
Purpose: retrieve, validate, and decode BCMA SPROM or fallback platform-provided calibration/configuration data.

Important symbols/configuration: fallback registration via `bcma_arch_register_fallback_sprom`; CRC helpers `bcma_crc8`, `bcma_sprom_crc`, `bcma_sprom_check_crc`; availability/offset checks `bcma_sprom_ext_available`, `bcma_sprom_onchip_available`, `bcma_sprom_onchip_offset`; parser `bcma_sprom_extract_r8`; top-level `bcma_sprom_get`.

Dependencies/integration: reads through chipcommon registers, uses `ssb_sprom` layout constants from included headers, and is invoked from `main.c` before full core init.

Risks: only SPROM revisions 8–11 are accepted; parser is macro-heavy and tightly coupled to SSB layout constants; fallback behavior can mask bad hardware reads if platform code supplies data.

Study notes: external SPROM has priority over OTP; BCM4331/43431 temporarily toggle external PA lines around the SPROM read.
