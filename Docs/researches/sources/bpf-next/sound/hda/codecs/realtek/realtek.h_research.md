# Research: sources/bpf-next/sound/hda/codecs/realtek/realtek.h

Source group: `group-004222-f08ba3bfad41`
Grouped report: `Docs/researches/groups/group-004222-f08ba3bfad41_research.md`

## `sources/bpf-next/sound/hda/codecs/realtek/realtek.h`
Header for the Realtek helper layer, defining `struct alc_spec`, common enums for amp init and headset modes/types, COEF/GPIO APIs, fixup declarations, inline PM-aware mutex guards, and convenience macros such as `alc_read_coef_idx()` and `rename_ctl()`. `alc_spec` is the shared state contract between per-codec driver files and `realtek.c`: it carries parser flags, GPIO state, LED config, headset pins/mode, hooks, PLL info, cached `coef0`, and component binding state. Dependencies include the HDA generic framework, LED/input/ACPI/I2C/SPI headers, and the side-codec component interface. Study note: understanding this struct is essential because most variant drivers only populate fields/hooks and let `realtek.c` interpret them.
