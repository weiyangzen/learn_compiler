# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/dump.c

Source group: `group-002807-25a6eda25fd6`
Grouped report: `Docs/researches/groups/group-002807-25a6eda25fd6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/dump.c`
- Purpose: reads firmware/ROM error tables and emits human-readable kernel log diagnostics, separate from binary devcoredump generation.
- Important symbols/configuration: on-device error table layouts (`iwl_error_event_table`, `iwl_umac_error_event_table`, `iwl_tcm_error_event_table`, `iwl_rcm_error_event_table`), dump helpers per processor (`iwl_fwrt_dump_lmac_error_log()`, `_umac_`, `_tcm_`, `_rcm_`, `_iml_`, `_fseq_regs()`), and `iwl_fwrt_read_err_table()` for lightweight validity/error-ID probing.
- Dependencies/integration: uses transport memory/PRPH access, device-family gates, PNVM naming (`iwl_pnvm_get_fs_name()`), and assert-description lookup from `img.c`.
- Risks: these structs rely on 32-bit MMIO reads with already-converted endianness, so field layout comments matter; `iwl_fwrt_dump_lmac_error_log()` may reset/reactivate the NIC if it sees a hardware-error sentinel before reading the log, which is a nontrivial side effect.
- Study notes: this file is for console diagnostics, not coredump serialization. The “Do not change this output” comment in the LMAC path signals external tooling depends on exact log text.
