# Research: sources/bpf-next/sound/soc/codecs/da7219-aad.h

Source group: `group-004285-009cac1a189d`
Grouped report: `Docs/researches/groups/group-004285-009cac1a189d_research.md`

## `sources/bpf-next/sound/soc/codecs/da7219-aad.h`
- Purpose: private AAD register map, bitfields, timing constants, state struct, and exported helper prototypes for the DA7219 accessory-detection path.
- Important symbols: register block `DA7219_ACCDET_STATUS_A` through `DA7219_ACCDET_CONFIG_8`; event masks like `DA7219_E_JACK_INSERTED_MASK`; aggregate report mask `DA7219_AAD_REPORT_ALL_MASK`; timing constants for micbias checks and HP test; `struct da7219_aad_priv` holding work items, IRQ, jack pointer, pulse config, and insertion state.
- Dependencies/configuration: depends on ALSA SoC core types, jack API, and public AAD enum definitions from `<sound/da7219-aad.h>`.
- Integration role: this is the bridge between generic codec code and AAD implementation, exposing `da7219_aad_jack_det()`, suspend/resume shims, init/exit, and I2C probe helper.
- Risks: header mixes hardware ABI and driver-private runtime state, so register/mask mistakes propagate widely. Comments contain a typo (`DA7322`), which is harmless but a signal to verify copied assumptions carefully.
- Study notes: useful as the decoding key for `da7219-aad.c`; most IRQ logic there is only readable when cross-referenced with these masks and timing macros.
