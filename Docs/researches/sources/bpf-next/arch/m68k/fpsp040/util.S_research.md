# Research: sources/bpf-next/arch/m68k/fpsp040/util.S

Source group: `group-000756-3aebb99b2787`
Grouped report: `Docs/researches/groups/group-000756-3aebb99b2787_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/util.S`
Provides shared utility logic: overflow/underflow result synthesis (`ovf_res`, `unf_sub`), opcode fetch (`get_fline`), destination-format and opclass decoders (`g_dfmtou`, `g_opcls`, `g_rndpr`), and integer register writeback via `reg_dest`. It depends on `mem_read`, `fpsp.h` frame fields like `CMDREG1B`, `CMDREG3B`, `FPCR_MODE`, and saved user registers; the dense table-driven rounding/result-selection code is the main place to study because it mediates IEEE behavior across many exception handlers.
