# Research: sources/bpf-next/sound/soc/sof/intel/Makefile

Source group: `group-004388-eca1bcffaa44`
Grouped report: `Docs/researches/groups/group-004388-eca1bcffaa44_research.md`

## `sources/bpf-next/sound/soc/sof/intel/Makefile`
- Purpose: maps Kconfig symbols to object lists for Intel SOF ACPI, Atom, HDA-common, HDA-codec, and PCI platform modules.
- Important objects: `snd-sof-intel-hda-common-y` aggregates core HDA plumbing (`hda-loader.o`, `hda-stream.o`, `hda-dsp.o`, `hda-ipc.o`, `telemetry.o`, `tracepoints.o`); `snd-sof-intel-hda-generic-y` adds generic HDA platform glue; per-platform objects pair transport-specific stubs like `pci-cnl.o` with platform descriptors like `cnl.o`.
- Configuration dependencies: `obj-$(CONFIG_...)` lines mirror Kconfig intermediate symbols, so family selectors such as `CONFIG_SND_SOC_SOF_INTEL_CNL` build a shared module for Cannonlake/Coffeelake/Cometlake class hardware.
- Integration role: the file makes clear that many visible per-SoC Kconfig options collapse onto fewer compiled implementations, especially for HDA-era platforms.
- Risks/study notes: object grouping matters for exported symbol namespaces and link visibility; `hda-probes.o` is conditional within `snd-sof-intel-hda-common`, so debug probe support is compiled into the common HDA object only when enabled.
