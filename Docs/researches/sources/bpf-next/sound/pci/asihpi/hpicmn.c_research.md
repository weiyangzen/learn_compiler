# Research: sources/bpf-next/sound/pci/asihpi/hpicmn.c

Source group: `group-004236-d38fb8495526`
Grouped report: `Docs/researches/groups/group-004236-d38fb8495526_research.md`

## `sources/bpf-next/sound/pci/asihpi/hpicmn.c`
- Purpose: shared runtime support for adapter registry, subsystem-level common messages, response validation, and host-side mixer control cache parsing/servicing.
- Important symbols/configuration: global `adapters` list with lock; `hpi_add_adapter()`, `hpi_delete_adapter()`, `hpi_find_adapter()`. Cache path uses `control_cache_alloc_check()`, `find_control()`, `hpi_check_control_cache[_single]()`, and `hpi_cmn_control_cache_sync_to_msg[_single]()`.
- Dependencies/integration: used by both 6000 and 6205 backends. Expects DSP-populated cache buffers to contain `struct hpi_control_cache_info`-prefixed variable-size records matching definitions in `hpi_internal.h`.
- Risks/study notes: cache initialization is lazy and trusts DSP-provided sizes/types; malformed cache content can disable caching or misindex controls. Adapter duplication is handled by relocating to a free slot, which changes externally visible index. Response validation only checks type/object/function, not size/content.
