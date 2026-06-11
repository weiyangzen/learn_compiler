# Research: sources/bpf-next/drivers/edac/pnd2_edac.h

Source group: `group-001282-56f1614507de`
Grouped report: `Docs/researches/groups/group-001282-56f1614507de_research.md`

## `sources/bpf-next/drivers/edac/pnd2_edac.h`
- Purpose: register-layout/bitfield header for the Pondicherry2 driver.
- Important symbols: packed bitfield structs for bridge registers (`b_cr_*`) and d-unit registers (`d_cr_*`), plus per-register port/offset/read-opcode macros used by `RD_REG`/`RD_REGP`.
- Dependencies: consumed directly by `pnd2_edac.c`; assumes 32-bit register layout matches C bitfield ordering on target builds.
- Integration role: defines the hardware schema that the driver uses for static register snapshots and decode decisions.
- Risks: C bitfields for hardware registers are layout-sensitive and harder to audit than mask/shift helpers; incorrect compiler/ABI assumptions would break decode logic.
- Study notes: this file is the vocabulary for the address-decoder; many “magic” fields in `pnd2_edac.c` come from these structs.
