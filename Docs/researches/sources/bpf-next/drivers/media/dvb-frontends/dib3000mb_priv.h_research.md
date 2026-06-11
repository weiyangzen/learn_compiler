# Research: sources/bpf-next/drivers/media/dvb-frontends/dib3000mb_priv.h

Source group: `group-002110-f149ababf3ba`
Grouped report: `Docs/researches/groups/group-002110-f149ababf3ba_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/dib3000mb_priv.h`
- Purpose: private register map, constant tables, helper macros, and internal state definition for the DiB3000M-B demod.
- Important symbols: `rd`, `wr`, and `wr_foreach` wrap register IO; `struct dib3000_state` holds frontend state and cached timing/frequency info; the file defines nearly all register addresses, default values, and table-driven init data used by `dib3000mb.c`.
- Dependencies: `dib3000_state` embeds public `dib3000_config`; macros assume callers return `-EREMOTEIO` on write failure.
- Integration role: this file is effectively the hardware contract for `dib3000mb.c`; the `.c` file is mostly sequencing around these register definitions and lookup tables.
- Risks: `wr_foreach` only logs size mismatches and still iterates; many arrays and constants are `static` in the header, which is fine for single-user inclusion but would duplicate storage across translation units; several register names remain `UNK_*`, which limits maintainability.
- Study notes: the header contains the real tuning vocabulary: bandwidth tables, AGC bandwidth presets, impulse-noise presets, filter coefficients, lock masks, FIFO/PID register layout, and monitoring register addresses.
