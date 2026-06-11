# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_diag.c

Source group: `group-002516-4187c1a56e67`
Grouped report: `Docs/researches/groups/group-002516-4187c1a56e67_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_diag.c`
- Purpose: implements ethtool self-test helpers for register, EEPROM, and link diagnostics.
- Important symbols/configuration: `reg_test[]` drives the register test plan; `reg_pattern_test()` writes fixed patterns and checks masked readback; `reg_set_and_check()` does direct set/read validation; `igc_reg_test()`, `igc_eeprom_test()`, `igc_link_test()` are exported entry points.
- Dependencies: uses `rd32/wr32`, `IGC_*` register macros, `hw->nvm.ops.validate`, `igc_has_link()`, `ssleep()`, and netdev logging. Data layout for tests comes from `struct igc_reg_test` in `igc_diag.h`.
- Integration role: called by ethtool offline/online self-tests in `igc_ethtool.c`; touches live hardware state and restores prior register values after each probe.
- Risks/study notes: this is destructive test code for some registers and assumes writes are safe in the current device state. `igc_link_test()` hardcodes a 5-second sleep and only checks carrier presence, so it is more smoke test than deep validation. Interrupt/loopback slots are not implemented here.
