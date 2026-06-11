# Research: sources/bpf-next/drivers/nfc/microread/Makefile

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/nfc/microread/Makefile`
- Purpose: build rules for microread core plus I2C/MEI frontends.
- Important symbols/config: `microread.o` is core; `microread_i2c.o` and `microread_mei.o` are single-object transport modules from `i2c.o` and `mei.o`.
- Integration/risk/study notes: module composition is intentionally thin: transport objects depend on exported `microread_probe()/remove()` from the core and optionally on shared `mei_phy.o`.
