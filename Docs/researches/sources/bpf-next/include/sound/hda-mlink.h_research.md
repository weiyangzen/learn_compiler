# Research: sources/bpf-next/include/sound/hda-mlink.h

Source group: `group-003850-cca495d3c5ef`
Grouped report: `Docs/researches/groups/group-003850-cca495d3c5ef_research.md`

## `sources/bpf-next/include/sound/hda-mlink.h`
- Purpose: conditional API for Intel HDA multi-link / extended multi-link support, especially SOF HDA and SoundWire integration.
- Important symbols/configuration: real function declarations under `CONFIG_SND_SOC_SOF_HDA_MLINK` for init/free, interrupt control, sync period programming, sync arm/go/wait, power up/down, SoundWire-specific helpers, link lookup, offload, suspend/resume, and microphone privacy state; fallback static inline stubs otherwise.
- Dependencies: forward-declares `struct hdac_bus` and `struct hdac_ext_link`; uses `struct mutex`, `u16`, `u32`, and `bool` via surrounding kernel headers.
- Integration role: abstracts optional multi-link hardware features behind one header so callers can compile regardless of config.
- Risks: config-disabled builds return harmless-looking defaults like `0`, `false`, or `NULL`. Callers must not confuse “feature absent” with “operation succeeded”. The `_unlocked` variants explicitly require external locking discipline.
- Study notes: separate generic EML operations from the SoundWire-specialized `*_sdw_*` subset; the stubs are part of the contract.
