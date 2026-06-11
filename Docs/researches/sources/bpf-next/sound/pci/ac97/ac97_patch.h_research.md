# Research: sources/bpf-next/sound/pci/ac97/ac97_patch.h

Source group: `group-004234-cf3c3774cd1e`
Grouped report: `Docs/researches/groups/group-004234-cf3c3774cd1e_research.md`

## `sources/bpf-next/sound/pci/ac97/ac97_patch.h`
Purpose: local macro/prototype header supporting AC'97 patch code. It standardizes mixer-control descriptors and enum metadata used heavily by `ac97_patch.c`.

Important symbols/configuration: `AC97_SINGLE_VALUE` and `AC97_PAGE_SINGLE_VALUE` pack register/shift/mask/invert/page information into `private_value`. `AC97_SINGLE`, `AC97_PAGE_SINGLE`, and `AC97_DOUBLE` generate `snd_kcontrol_new` initializers for common mixer patterns. `struct ac97_enum` plus `AC97_ENUM_*` support enum controls backed by `snd_ac97_*enum_double` helpers.

Dependencies: assumes ALSA control types/macros and internal AC'97 helper functions declared here but implemented in `ac97_codec.c` and related code. The declarations are `static`, so this header is meant for inclusion only inside the AC'97 implementation unit set, not as public API.

Integration role: removes boilerplate from per-codec patch tables and encodes the implicit ABI between control descriptions and generic AC'97 `get/put/info` callbacks.

Risks: the bit-packing scheme in `private_value` is non-obvious and easy to misuse; page-aware controls rely on consumers decoding bit 25+ correctly. Because this is an internal header with `static` prototypes, moving code across translation units would break expectations.

Study notes: read this first before reading control tables in `ac97_patch.c`; most of that file is declarative once these macros are understood.
