# Research: sources/bpf-next/drivers/i2c/busses/i2c-ccgx-ucsi.h

Source group: `group-001907-2e09848ac3ff`
Grouped report: `Docs/researches/groups/group-001907-2e09848ac3ff_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-ccgx-ucsi.h`
- Purpose: public header for the CCGx UCSI instantiation helper.
- Important symbols/config: forward declarations for `i2c_adapter`, `i2c_client`, `software_node`, and prototype for `i2c_new_ccgx_ucsi()`.
- Dependencies/integration: intended to be included by other drivers needing to spawn the helper-created client.
- Risks/study notes: no additional ABI beyond the single constructor; include guard name is local and simple.
