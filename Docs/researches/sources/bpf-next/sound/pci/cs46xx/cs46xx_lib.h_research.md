# Research: sources/bpf-next/sound/pci/cs46xx/cs46xx_lib.h

Source group: `group-004241-e26350dfd8ab`
Grouped report: `Docs/researches/groups/group-004241-e26350dfd8ab_research.md`

## `sources/bpf-next/sound/pci/cs46xx/cs46xx_lib.h`
- Purpose: shared driver header for BA0/BA1 memory sizing, period-size policy, SCB relationship constants, register read/write helpers, and the exported interface to SPOS/DSP helper code.
- Important symbols/configuration: BA memory sizes (`CS46XX_BA0_SIZE`, `CS46XX_BA1_*`), `CS46XX_FRAGS`, `SCB_*` parent-link modes, and old-image geometry (`BA1_DWORD_SIZE`, `BA1_MEMORY_COUNT`) are the basic hardware/config contracts.
- Key implementation detail: `snd_cs46xx_poke()`, `snd_cs46xx_peek()`, `snd_cs46xx_pokeBA0()`, and `snd_cs46xx_peekBA0()` encode the banked BA1 addressing model by using `reg >> 16` and `bank+1` to select remapped regions.
- Dependencies/integration: all major implementation units depend on these helpers and prototypes; the new-DSP API surface declared here is broad, covering module loading, SCB creation/removal, PCM-channel graph management, SPDIF/capture toggles, procfs hooks, and volume updates.
- Risks: this header exposes a large, loosely typed internal API; it also declares `cs46xx_dsp_create_codec_in_scb()` twice, which is harmless but signals manual maintenance and possible drift.
- Study notes: read this as the contract boundary between generic chip control and DSP-specific graph management; the address helper semantics matter when interpreting all `(symbol_or_scb_addr + offset) << 2` register writes in the `.c` files.
