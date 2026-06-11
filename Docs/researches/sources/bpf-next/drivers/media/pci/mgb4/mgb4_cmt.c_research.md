# Research: sources/bpf-next/drivers/media/pci/mgb4/mgb4_cmt.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_cmt.c`
- **Purpose/integration:** Programs FPGA Clock Management Tile registers for input/output pixel-clock families. `mgb4_cmt_set_vout_freq()` picks the nearest supported frequency via `freq_srch()` and writes a 15-register sequence; `mgb4_cmt_set_vin_freq_range()` selects between two input clock ranges and writes 13 registers.
- **Risks/study notes:** The giant static tables are precomputed hardware values and effectively firmware ABI. `freq_srch()` returns nearest supported frequency rather than exact-match-only, so callers must tolerate quantization; the returned frequency is the authoritative value.
