# Research: sources/bpf-next/sound/pci/asihpi/hpicmn.h

Source group: `group-004236-d38fb8495526`
Grouped report: `Docs/researches/groups/group-004236-d38fb8495526_research.md`

## `sources/bpf-next/sound/pci/asihpi/hpicmn.h`
- Purpose: shared declarations for adapter objects, cache objects, IRQ query callback type, and common helper APIs.
- Important symbols/configuration: `struct hpi_adapter_obj` is the per-adapter anchor used by all backends, holding PCI resources, type/index, DSP lock, crash count, cache flag, backend-private pointer, IRQ callback, and hostbuffer status pointers. `struct hpi_control_cache` wraps parsed cache metadata and lookup table.
- Dependencies/integration: backends populate `priv`, cache flags, IRQ callback, and hostbuffer pointers; `hpicmn.c` owns the functions declared here.
- Risks/study notes: this struct is copied into the global adapter array by value in `hpi_add_adapter()`, so callers must ensure embedded pointers remain valid after copy and must re-fetch with `hpi_find_adapter()` when needed.
