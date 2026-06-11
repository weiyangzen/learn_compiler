# Research: sources/bpf-next/drivers/media/dvb-frontends/drxd_firm.c

Source group: `group-002114-af91b18f7b27`
Grouped report: `Docs/researches/groups/group-002114-af91b18f7b27_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/drxd_firm.c`
Purpose: static firmware/register-programming tables for DRXD A2/B1 variants. This file is data-heavy and supplies the byte streams consumed by `WriteTable()` in `drxd_hard.c`.

Important symbols/configuration:
- Encoding macros:
  - `ADDRESS`, `LENGTH`, `DATA16`
  - `WRBLOCK(a,l)` for block writes, `WR16(a,d)` for single 16-bit register writes
  - `END_OF_TABLE` sentinel `0xFFFFFFFF`
- HI patch tables:
  - `DRXD_InitAtomicRead` installs a tiny helper routine in HI RAM.
  - `DRXD_HiI2cPatch_1` and `_3` patch B1 I2C-address selection behavior using MPEG output pins.
- Initialization/reset tables grouped by subsystem and chip revision:
  - FE: `DRXD_InitFEA2_1/_2`, `DRXD_InitFEB1_1/_2`
  - CP/CE/EQ/EC: `DRXD_InitCPA2`, `DRXD_InitCEA2`, `DRXD_InitEQA2`, `DRXD_InitECA2`, and B1 equivalents
  - reset helpers: `DRXD_ResetCEFR`, `DRXD_ResetECRAM`, `DRXD_ResetECA2`
  - SC: `DRXD_InitSC`
  - diversity: `DRXD_InitDiversityFront`, `DRXD_InitDiversityEnd`, `DRXD_DisableDiversity`, `DRXD_StartDiversityFront`, `DRXD_StartDiversityEnd`, `DRXD_DiversityDelay8MHZ`, `DRXD_DiversityDelay6MHZ`

Dependencies:
- `drxd_firm.h` and thus the register/bitfield namespace from `drxd_map_firm.h`
- Consumed exclusively through `WriteTable()` and table-pointer selection in `drxd_hard.c`

Integration role:
- Encodes most hardware bring-up policy: FE/CP/CE/EQ/EC defaults, shadow-register corrections, reset sequences, and diversity mode presets.
- Separates A2 and B1 silicon paths without branching in the table application code.

Risks:
- Tables are opaque bytecode-like data; accidental edits are hard to review.
- Comments note the file should be generated from settings, but it is hand-maintained here.
- Some reset logic is duplicated inline instead of reusing `DRXD_ResetECRAM`, increasing drift risk.
- Register sequences are order-sensitive; incorrect length/address pairs would silently corrupt hardware state.

Study notes:
- `WRBLOCK` lengths are in 16-bit words, while `WriteTable()` multiplies by 2 before writing bytes.
- B1 diversity and I2C patching rely on many `B_*` register definitions from the map header.
- The file contains no executable control flow beyond static array layout; interpretation happens in `drxd_hard.c`.
