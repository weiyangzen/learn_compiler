# Research: sources/bpf-next/drivers/ntb/hw/intel/Makefile

Source group: `group-002928-d56f44fbeb7c`
Grouped report: `Docs/researches/groups/group-002928-d56f44fbeb7c_research.md`

## `sources/bpf-next/drivers/ntb/hw/intel/Makefile`
Kbuild wiring for the Intel NTB driver.

- Builds composite object `ntb_hw_intel.o` when `CONFIG_NTB_INTEL` is enabled.
- Statically links three generation-specific translation units: `ntb_hw_gen1.o`, `ntb_hw_gen3.o`, and `ntb_hw_gen4.o`.
- Integration role: the shared probe/dispatch layer lives in `ntb_hw_gen1.c`, while Gen3/Gen4 specializations contribute ops and init paths through the same module.
- Study note: this file shows that “gen1” source is also the common module entry point, not just legacy hardware support.
