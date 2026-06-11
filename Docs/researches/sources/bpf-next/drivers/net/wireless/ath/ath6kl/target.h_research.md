# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/target.h

Source group: `group-002751-e7a5cd6f70e8`
Grouped report: `Docs/researches/groups/group-002751-e7a5cd6f70e8_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/target.h`
- Purpose: register/ABI description for AR6003/AR6004 target interaction. It defines host-interest layout offsets, target address translation, board data sizes, debug-log structures, and numerous low-level register constants.
- Important symbols/config: `struct host_interest` is the shared memory contract used through `HI_ITEM(...)`; its field order is explicitly ABI-stable. `TARG_VTOP()` converts target virtual to physical addresses differently for AR6003 vs AR6004. Board-data sizing macros (`AR6003_BOARD_DATA_SZ`, `AR6004_BOARD_DATA_SZ`, etc.) directly control firmware upload slicing.
- Dependencies: consumed by init, main, and SDIO code for BMI/diag register access and firmware upload. The `SM`/`MS` bitfield helpers are used when programming clock/sleep registers.
- Integration role: this header is the canonical target-facing specification for all code that pokes registers or host-interest memory. It is effectively an ABI header between Linux driver and firmware/ROM.
- Risks: any change to `struct host_interest` layout breaks firmware compatibility; comments explicitly warn that positions must remain constant. Many numeric constants are magic hardware addresses with no type safety.
- Study notes: memorize the most reused pieces: `HI_ITEM()`, `TARG_VTOP()`, sleep/clock registers, and board data offsets. These explain most of the magic in `init.c` and `sdio.c`.
