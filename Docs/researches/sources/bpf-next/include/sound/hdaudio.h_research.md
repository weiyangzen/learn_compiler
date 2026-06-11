# Research: sources/bpf-next/include/sound/hdaudio.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/hdaudio.h`
- Core generic HD-audio framework: device, driver, bus, ring buffer, and stream abstractions beneath legacy and ASoC HDA stacks.
- Important symbols: `hdac_device`, `hdac_driver`, `hdac_bus`, `hdac_stream`, `snd_hdac_*` bus/codec/stream APIs, power-management helpers, aligned MMIO helpers, generic `snd_array`, and controller matching macros.
- Dependencies: Linux device/PCI/PM/timecounter APIs, ALSA PCM/memalloc, `hda_verbs.h`, Intel i915 component header.
- Integration role: transport/control-plane center of HDA; higher-level codec headers mostly wrap these types and APIs.
- Risks/study notes: broad state surface area (CORB/RIRB, unsolicited queues, runtime PM, stream timestamps, link power); config-dependent no-op PM helpers can hide missing power sequencing in test builds.
