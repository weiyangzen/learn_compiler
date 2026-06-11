# Research: sources/bpf-next/include/linux/most.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/most.h`
- Public API for MOST core, adapter drivers (HDMs), and components (AIMs). Models channel capabilities/configuration, buffer objects (`mbo`), interfaces, and pluggable components.
- Important symbols: `struct most_interface`, `struct most_component`, `struct mbo`, `struct most_channel_capability`, `struct most_channel_config`, plus registration/control APIs like `most_register_interface()`, `most_register_component()`, `most_start_channel()`.
- Integration role: MostCore owns MBO lifecycle and routing between interface drivers and higher-level components; sysfs/configfs hooks are exposed through the API.
- Risks/study notes: ownership rules around `mbo` are the key contract and are documented in detail. Unreturned MBOs on unload/deregister are explicitly called out as leak-prone.
