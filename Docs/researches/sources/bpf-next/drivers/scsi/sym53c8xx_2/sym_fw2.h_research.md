# Research: sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_fw2.h

Source group: `group-003282-a908f7cdf414`
Grouped report: `Docs/researches/groups/group-003282-a908f7cdf414_research.md`

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_fw2.h`

- Purpose: defines the controller “firmware” image as C data for the Symbios/LSI SCRIPTS engine. `SYM_FWA_SCR`, `SYM_FWB_SCR`, and `SYM_FWZ_SCR` model labeled script regions; the three static initializers are the actual instruction streams and data slots downloaded to chip RAM or run from host memory.
- Important symbols/configuration:
  - Struct field sizes are the label map. Comments explicitly warn that changing script contents requires updating array lengths.
  - Heavy compile-time shaping via `SYM_CONF_TARGET_ROLE_SUPPORT`, `SYM_CONF_IARB_SUPPORT`, `SYM_CONF_DMA_ADDRESSING_MODE`, `SYM_CONF_MAX_TASK`, and `SYM_CONF_MAX_SG`.
  - `DATA_IN`/`DATA_OUT` bodies are placeholders filled at runtime; many jumps use `PADDR_A/B(...)` and `offsetof(...)` into driver-owned C structs like `sym_ccb`, `sym_dsb`, `sym_tcb`, `sym_lcb`, `sym_hcb`.
  - `SCRIPTA` covers hot-path execution: queue fetch, selection, phase dispatch, data moves, completion, disconnect/reselect, and phase-mismatch mini-scripts (`pm0_*`, `pm1_*`).
  - `SCRIPTB` holds slower/error/negotiation paths: abort selection, extended message parsing, negotiation replies, data overrun handling, reselect aborts, bad status, phase-mismatch save logic, WSR residue handling, and script data slots (`zero`, `scratch`, `done_pos`, `startpos`, `targtbl`).
  - `SCRIPTZ` is a tiny snoop/cache-coherency test program.
- Dependencies/integration:
  - Consumed by firmware setup/patch/bind code in the host driver; `sym_hipd.c` references many labels by address (`SCRIPTA_BA`, `SCRIPTB_BA`, `SCRIPTZ_BA`) and depends on exact layout.
  - Tightly coupled to chip registers and SCSI message/status constants via macros such as `SCR_MOVE_TBL`, `SCR_INT`, `SCR_WAIT_RESEL`, `M_*`, `SIR_*`, `HF_*`, `HS_*`.
- Risks:
  - Extremely brittle ABI between script image and C structs: any struct layout drift or wrong `offsetof()` target breaks hardware execution.
  - Conditional compilation changes array sizes and label addresses; mixing config variants with wrong patch/bind logic would be catastrophic.
  - Comments identify critical regions (`GETJOB_BEGIN..END`, `DONE..DONE_END`, abort/reselect paths) where interruption may force full reset.
  - Several chip-specific errata workarounds are embedded inline (`C1010-33`, `C1010-66`, WSR handling); changes need hardware-context awareness.
- Study notes:
  - Read this as microcode, not ordinary C data. The section comments are the control-flow guide.
  - Track the scheduler loop first: `start -> select -> dispatch -> {data/msg/status} -> complete/done`.
  - The `pm_*` and `wsr_*` blocks are central for phase mismatch and odd-byte residue behavior.
