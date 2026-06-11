# Research: sources/bpf-next/include/sound/emu8000_reg.h

Source group: `group-003850-cca495d3c5ef`
Grouped report: `Docs/researches/groups/group-003850-cca495d3c5ef_research.md`

## `sources/bpf-next/include/sound/emu8000_reg.h`
- Purpose: macro layer for composing EMU8000 register commands and performing typed register reads/writes.
- Important symbols/configuration: data-port address macros (`EMU8000_DATA0`..`DATA3`, `EMU8000_PTR`); `EMU8000_CMD(reg, chan)`; a large family of `*_READ` and `*_WRITE` macros mapping named logical registers to `snd_emu8000_peek*`/`poke*`; undocumented `EMU8000_HWCF7_WRITE`.
- Dependencies: expects `struct snd_emu8000` and the low-level accessors from `emu8000.h`.
- Integration role: gives the rest of the driver readable names for a heavily multiplexed register interface.
- Risks: these are macros, not inline functions, so argument side effects would be unsafe. The command format `(reg << 5) | chan` is central; any mismatch breaks all access.
- Study notes: useful as a Rosetta stone when reading EMU8000 voice setup code, since it converts opaque port writes into named operations.
