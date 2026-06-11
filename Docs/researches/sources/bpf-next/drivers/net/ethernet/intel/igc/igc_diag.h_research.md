# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_diag.h

Source group: `group-002516-4187c1a56e67`
Grouped report: `Docs/researches/groups/group-002516-4187c1a56e67_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_diag.h`
- Purpose: public interface and small data model for driver diagnostics.
- Important symbols/configuration: prototypes for `igc_reg_test`, `igc_eeprom_test`, `igc_link_test`; `struct igc_reg_test` describes a register block, iteration length, test type, mask, and write value; test type enums are `PATTERN_TEST`, `SET_READ_TEST`, `TABLE32_TEST`, `TABLE64_TEST_LO`, `TABLE64_TEST_HI`.
- Dependencies: depends on `struct igc_adapter` being visible from the including translation unit; intended for `igc_diag.c` and `igc_ethtool.c`.
- Integration role: defines the table-driven contract that lets ethtool self-test code stay generic while the actual register list lives in `igc_diag.c`.
- Risks/study notes: comments describe possible “setup-only” writes, but no dedicated test type exists for that in this header. The API surface is intentionally small.
