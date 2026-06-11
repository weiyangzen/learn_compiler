# Research: sources/bpf-next/sound/soc/intel/avs/core.c

Source group: `group-004358-f4154d1bdc42`
Grouped report: `Docs/researches/groups/group-004358-f4154d1bdc42_research.md`

## `sources/bpf-next/sound/soc/intel/avs/core.c`
Purpose: main PCI/HDA driver for Intel AVS, covering bus bring-up, codec probing, IRQ handling, firmware-first boot scheduling, PM, and platform descriptors. Key areas are PCI probe/remove/shutdown, custom HDA chip/stream initialization, split IRQ handling for HDA streams and DSP IPC, suspend/resume flows (`avs_suspend_common()` / `avs_resume_common()`), and the large `avs_spec`/PCI-ID tables. Dependencies are extensive: HD-audio core/ext APIs, i915 audio component hooks, ACPI NHLT, firmware loader, board selection, IPC, debugfs, and per-platform DSP ops. Integration role: it is the root driver that owns the controller, boots firmware, enumerates codecs/boards, and manages runtime/system power. Risks/study notes: `avs_hdac_acquire_irq()` requests two handlers on the same PCI IRQ vector, which is unusual and worth reviewing with current kernel IRQ APIs; suspend/resume has multiple special cases for D0ix and low-power paths, so failure handling can be subtle.
