# Research: sources/bpf-next/drivers/clk/clk-palmas.c

Source group: `group-001097-fa3acff996f8`
Grouped report: `Docs/researches/groups/group-001097-fa3acff996f8_research.md`

## `sources/bpf-next/drivers/clk/clk-palmas.c`
- Purpose: PMIC clock driver for Palmas 32 kHz outputs, with optional external sleep-pin control.
- Key symbols/config: `struct palmas_clk32k_desc` describes per-output register/mask/delay data; `palmas_clks_ops` implements prepare/unprepare/state for fixed 32768 Hz clocks; DT match data selects either `clk32kg` or `clk32kgaudio`.
- Dependencies/integration/risks: depends on Palmas MFD helpers like `palmas_update_bits()`, `palmas_read()`, and `palmas_ext_control_req_config()`; probe parses `ti,external-sleep-control`, preconfigures sleep behavior, registers the clock, then adds an OF provider; externally controlled clocks are treated as always prepared and are never locally disabled.
