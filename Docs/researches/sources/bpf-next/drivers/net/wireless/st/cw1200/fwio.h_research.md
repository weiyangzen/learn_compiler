# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/fwio.h

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/fwio.h`
- Declares firmware/SDD filenames and the firmware loader API.
- The public pieces are `cw1200_load_firmware()` and `cw1200_dpll_from_clk()`, plus two SDD TLV element IDs used by later SDD parsing.
- Integration role: shared constants linking `main.c`, `fwio.c`, and `sta.c` SDD handling.
- Study note: filename selection is runtime-conditional on hardware revision rather than compile-time configuration.
