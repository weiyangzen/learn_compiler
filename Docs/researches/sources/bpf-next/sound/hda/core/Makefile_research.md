# Research: sources/bpf-next/sound/hda/core/Makefile

Source group: `group-004226-c94e55fa80f8`
Grouped report: `Docs/researches/groups/group-004226-c94e55fa80f8_research.md`

## `sources/bpf-next/sound/hda/core/Makefile`
Purpose: composes the generic HDA core library objects and optional extensions.

Important symbols/configuration:
- `snd-hda-core-y` includes bus/device/sysfs/regmap/controller/stream/array/hdmi helpers and trace support.
- Optional additions: `component.o` under `CONFIG_SND_HDA_COMPONENT`, `i915.o` under `CONFIG_SND_HDA_I915`.
- Builds auxiliary modules `snd-intel-dspcfg` and `snd-intel-sdw-acpi`.
- `obj-$(CONFIG_SND_HDA_EXT_CORE) += ext/`.

Dependencies:
- Kconfig flags from `core/Kconfig`.

Integration role:
- Defines the reusable controller-independent library consumed by controller frontends.

Risks:
- Trace compilation again depends on custom include flags (`CFLAGS_trace.o := -I$(src)`).

Study notes:
- This file shows the split between generic HDA core, extended core, and Intel-specific side libraries.
