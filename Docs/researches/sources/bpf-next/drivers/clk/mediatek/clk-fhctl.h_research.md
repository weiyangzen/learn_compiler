# Research: sources/bpf-next/drivers/clk/mediatek/clk-fhctl.h

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-fhctl.h`
Public interface for FHCTL support: declares `enum fhctl_variant`, the register offset table, and entry points for retrieving ops and initializing hardware. It depends on `clk-pllfh.h` types and is the ABI between generic FHCTL code and SoC-specific PLLFH descriptions; study focus is on how offset tables parameterize reused hopping logic.
