# Research: sources/bpf-next/sound/hda/codecs/hdmi/Makefile

Source group: `group-004220-05e9ef0dce93`
Grouped report: `Docs/researches/groups/group-004220-05e9ef0dce93_research.md`

## `sources/bpf-next/sound/hda/codecs/hdmi/Makefile`
- Purpose: maps Kconfig symbols to codec-specific module objects under `sound/hda/codecs/hdmi`.
- Important symbols/config:
  shared include path via `subdir-ccflags-y += -I$(src)/../../common`;
  module compositions such as `snd-hda-codec-hdmi-y := hdmi.o eld.o` and one-object vendor drivers like `atihdmi.o`, `intelhdmi.o`, `nvhdmi.o`.
- Dependencies: the generic HDMI module explicitly bundles `eld.o`, showing ELD parsing is a reusable support unit rather than vendor-local logic.
- Integration role: build-layer evidence for the architecture implied by Kconfig: generic/shared HDMI support plus vendor-specific probe/init shims.
- Risks: object naming is close but not identical to config symbols, so tracing final module contents requires checking both Kconfig and Makefile; the common include path means local headers from `sound/hda/common` are part of this subsystem’s ABI surface.
- Study notes: start here when mapping source files to modules and understanding whether a symbol lands in a shared HDMI module or a vendor module.
