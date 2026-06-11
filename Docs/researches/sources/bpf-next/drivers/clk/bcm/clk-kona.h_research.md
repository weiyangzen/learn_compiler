# Research: sources/bpf-next/drivers/clk/bcm/clk-kona.h

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/bcm/clk-kona.h`
- Purpose: descriptor schema, flags, helper macros, and public setup/init declarations for the Kona clock subsystem.
- Important symbols/configuration: flag machinery (`FLAG_*`), existence/state predicates (`gate_exists`, `divider_exists`, `selector_exists`, etc.), descriptor structs (`bcm_clk_gate`, `bcm_clk_div`, `bcm_clk_sel`, `bcm_clk_trig`, `peri_clk_data`, `ccu_data`), and initialization macros like `HW_SW_GATE`, `DIVIDER`, `FRAC_DIVIDER`, `SELECTOR`, `TRIGGER`, `KONA_CLK`.
- Dependencies: CCF/kernel headers only.
- Integration role: shared contract between board/SoC CCU descriptions and the setup/runtime code in `clk-kona-setup.c` and `clk-kona.c`.
- Risks: the design encodes significant semantics in flags and sentinel values (`BAD_CLK_INDEX`, `BAD_SCALED_DIV_VALUE`, `BAD_CLK_NAME`); misuse can silently change behavior rather than fail at compile time.
- Study notes: this header is dense but foundational. The divider comments are especially useful because they explain the scaled-divisor math used later in `clk-kona.c`.
