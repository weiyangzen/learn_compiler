# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/Makefile

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tests/Makefile`
- Purpose: KUnit build glue for the MLD test module.
- Important configuration: `iwlmld-tests-y += module.o hcmd.o utils.o link.o rx.o agg.o link-selection.o`; `ccflags-y += -I$(src)/../`; build gated by `CONFIG_IWLWIFI_KUNIT_TESTS`.
- Integration role: only the listed tests compile into the test object, so current KUnit coverage in this subset is limited to host-command naming, link logic, RX duplicate/reorder logic, and shared test utilities.
- Study notes: no unit tests in this subset for scan/session-protect/stats/thermal/time_sync/tlc.
