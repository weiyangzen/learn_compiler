# Research: sources/bpf-next/sound/soc/sdca/sdca_class_function.c

Source group: `group-004383-4db0184d1be9`
Grouped report: `Docs/researches/groups/group-004383-4db0184d1be9_research.md`

## `sources/bpf-next/sound/soc/sdca/sdca_class_function.c`
- Purpose: Auxiliary-bus driver for an individual SDCA function, combining function-specific regmap setup, function boot/init/FDL, dynamic ASoC component/DAI registration, IRQ population, and SoundWire stream hookup.
- Key symbols: `class_function_probe()` locates the matching parsed function, parses full DisCo metadata, builds regmap defaults/constants, optionally installs jack support, calls `sdca_asoc_populate_component()`, boots the function, and registers the component; `class_function_sdw_ops` bridges PCM startup/hw_params/free to SDCA helpers and SoundWire stream APIs.
- Dependencies/integration: depends on the parent `sdca_class_drv`, uses parser/regmap/FDL/IRQ/jack helpers from the core library, and binds only to declared function types in `class_function_id_table`.
- Risks/study notes: boot and runtime resume both manipulate function status, FDL, cache sync, and IRQ enablement under `init_lock`; the code assumes one parsed function per auxiliary device type match and currently supports only single-port SDW mappings.
