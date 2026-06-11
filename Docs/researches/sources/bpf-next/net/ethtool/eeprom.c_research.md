# Research: sources/bpf-next/net/ethtool/eeprom.c

Source group: `group-004058-c9317713ae99`
Grouped report: `Docs/researches/groups/group-004058-c9317713ae99_research.md`

## `sources/bpf-next/net/ethtool/eeprom.c`
Purpose: netlink GET handler for module EEPROM bytes, with support for paged access and a legacy fallback path. Important symbols: `eeprom_parse_request()`, `eeprom_prepare_data()`, `get_module_eeprom_by_page()`, `eeprom_fallback()`, and `ethnl_module_eeprom_request_ops`. Dependencies/integration: prefers SFP bus access or driver `get_module_eeprom_by_page`, blocks reads while module firmware flashing is active, and falls back to `ETHTOOL_GMODULEINFO`/`ETHTOOL_GMODULEEEPROM` helpers if page access is unsupported. Risks/study notes: request parsing intentionally limits reads to one half-page and forbids crossing the 128-byte low/high boundary; fallback emulation only maps pages via legacy offsets and special-cases SFF-8472 `0x51`, so newer page/bank semantics are not fully preserved there.
