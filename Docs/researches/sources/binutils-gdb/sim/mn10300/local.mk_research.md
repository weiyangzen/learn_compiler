# Research: sources/binutils-gdb/sim/mn10300/local.mk

Source group: `group-000630-da1df6b97510`
Grouped report: `Docs/researches/groups/group-000630-da1df6b97510_research.md`

## `sources/binutils-gdb/sim/mn10300/local.mk`
- Purpose: Automake fragment for building the MN10300 simulator library and runner.
- Important symbols/config: `AM_CPPFLAGS_%C%` fixes poll interval and target word geometry; `%C%_SIM_EXTRA_HW_DEVICES = mn103cpu mn103int mn103tim mn103ser mn103iop`; `BUILT_SOURCES` and `%C%_BUILT_SRC_FROM_IGEN` enumerate generated decode/engine files.
- Dependencies: relies on common simulator objects, hardware device objects, and `IGEN` to generate `icache`, `idecode`, `semantics`, `model`, `support`, `itable`, `engine`, and `irun` from `mn10300.igen`, `am33*.igen`, and `mn10300.dc`.
- Integration role: defines the generated-code pipeline and the link composition that `interp.o`/`op_utils.o` plug into.
- Risks: build correctness depends on `stamp-igen` freshness and explicit dependency tracking; generated sources are not version-agnostic and must match the instruction description inputs.
- Study notes: this file is the quickest map of which MN10300 pieces are handwritten versus generated.
