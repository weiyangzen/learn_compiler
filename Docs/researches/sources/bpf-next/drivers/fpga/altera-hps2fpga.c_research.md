# Research: sources/bpf-next/drivers/fpga/altera-hps2fpga.c

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/altera-hps2fpga.c`
- Purpose: bridge driver for SoCFPGA HPS<->FPGA paths (`hps2fpga`, `lwhps2fpga`, `fpga2hps`), combining reset control with L3 remap visibility.
- Important symbols: `struct altera_hps2fpga_data` includes reset, optional L3 regmap, remap mask, and clock; `_alt_hps2fpga_enable_set()` asserts/deasserts reset and updates cached `l3_remap_shadow`.
- Dependencies/config: DT match data selects bridge personality; obtains reset control from DT, clock via `devm_clk_get()`, and `altr,l3regs` syscon for bridges needing remap bits; optional `bridge-enable` property sets initial state.
- Integration role: registers named `fpga_bridge` instances for SoCFPGA region programming flows.
- Risks/study notes: `device_get_match_data()` returns pointers to static templates, and probe mutates those structures in place; that works only if one instance per match-data object is assumed.
