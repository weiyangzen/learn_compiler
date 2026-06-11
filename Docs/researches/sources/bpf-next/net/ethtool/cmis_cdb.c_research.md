# Research: sources/bpf-next/net/ethtool/cmis_cdb.c

Source group: `group-004058-c9317713ae99`
Grouped report: `Docs/researches/groups/group-004058-c9317713ae99_research.md`

## `sources/bpf-next/net/ethtool/cmis_cdb.c`
Purpose: CMIS CDB transport layer over module EEPROM page accesses, including module capability discovery, optional password validation, command execution, polling, reply handling, and EPL/LPL data writes. Important symbols: `ethtool_cmis_cdb_init()/fini()`, `ethtool_cmis_cdb_compose_args()`, `ethtool_cmis_wait_for_cond()`, `ethtool_cmis_cdb_execute_cmd()`, plus internal helpers for revision discovery, advertisement parsing, module-features query, checksuming, completion/status polling, and reply extraction. Dependencies/integration: depends on driver `get_module_eeprom_by_page` / `set_module_eeprom_by_page`, `module_fw` notification helpers, jiffies-based polling, and CMIS page/offset constants. Risks/study notes: commands are triggered by a two-step write sequence (body first, then CMDID), which is protocol-critical; timeouts and pre-reply sleeps are vendor-sensitive; errors often degrade to generic `-EBUSY/-EIO/-ETIMEDOUT` with optional human-readable `err_msg`, so callers rely on notification plumbing for good UX.
