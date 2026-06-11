# Research: sources/binutils-gdb/sim/testsuite/bfin/c_except_user_mode.S

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_except_user_mode.S`
- Purpose: validates user-mode execution and how `RAISE` events/privileged returns are handled after an `RTI` transition from boot code.
- Key items: installs the full EVT table, jumps to `STARTUSER`, then issues `RAISE 2` and `RAISE 5..15`; handlers mutate `I0-I3`, `M0-M3`, and return addresses.
- Integration/risk/study: this is really a privilege and return-path test more than a pure raise test; much of the logic depends on handlers skipping faulting instructions by patching `RETN/RETI/RETX`.
