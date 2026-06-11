# Research: sources/bpf-next/drivers/platform/x86/uv_sysfs.c

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/uv_sysfs.c`
- Purpose/integration: builds `/sys/firmware/sgi_uv` topology views for HPE/SGI UV systems, including base UV metadata, hub objects, per-hub ports, and parsed PCI topology entries. Initialization is built-in via `device_initcall()` unless compiled as a module.
- Key symbols/deps: global state tracks BIOS heap, enumerated hub/port buffers, ksets, and derived objects; `initial_bios_setup()` installs a UV BIOS heap and retrieves object count; `uv_hubs_init()`, `uv_ports_init()`, and `pci_topology_init()` create kobjects and sysfs files; helpers like `location_to_bpos()` and `cache_obj_to_cnode()` derive hub-to-cnode mappings from firmware location strings and geoid info.
- Risks/study notes: this code is firmware-string and allocation heavy. Manual parsing of topology lines and hub location strings is brittle, cleanup paths are complex, and most state is global. For study, focus on the init/unwind sequence and on how firmware data is transformed into sysfs objects rather than on individual attributes.
