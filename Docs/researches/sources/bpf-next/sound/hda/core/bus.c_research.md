# Research: sources/bpf-next/sound/hda/core/bus.c

Source group: `group-004226-c94e55fa80f8`
Grouped report: `Docs/researches/groups/group-004226-c94e55fa80f8_research.md`

## `sources/bpf-next/sound/hda/core/bus.c`
Purpose: initializes the generic HD-audio bus object, command execution defaults, unsolicited event queueing, device list management, and aligned-MMIO helpers.

Important symbols/configuration:
- `snd_hdac_bus_init/exit()`, `snd_hdac_bus_exec_verb[_unlocked]()`.
- Event pipeline: `snd_hdac_bus_queue_event()` and workqueue handler `snd_hdac_bus_process_unsol_events()`.
- Codec registration helpers: `snd_hdac_bus_add_device()` / `snd_hdac_bus_remove_device()`.
- Optional aligned MMIO helpers under `CONFIG_SND_HDA_ALIGNED_MMIO`.

Dependencies:
- `struct hdac_bus`, `struct hdac_device`, `struct hdac_driver`, workqueues, locking, default verb ops from `controller.c`.

Integration role:
- Base object every controller driver builds on; owns stream/codec lists, command mutex, reg lock, and unsolicited event dispatch.

Risks:
- Unsolicited queue uses circular indices without explicit overflow handling; overwrites are possible if producers outrun work processing.
- `snd_hdac_bus_process_unsol_events()` drops the spinlock before invoking driver callbacks, which is correct for sleeping but means device state can change mid-drain.

Study notes:
- `bus->sdo_limit = 8` is a spec-derived default later overridden by Tegra.
