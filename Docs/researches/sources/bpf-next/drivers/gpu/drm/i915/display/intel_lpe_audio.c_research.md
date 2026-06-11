# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_lpe_audio.c

Source group: `group-001663-1b37d7438444`
Grouped report: `Docs/researches/groups/group-001663-1b37d7438444_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_lpe_audio.c`
Purpose: bridge between i915 and the standalone HDMI-LPE ALSA driver on selected Atom platforms, exposing MMIO/IRQ resources through a child platform device and forwarding hotplug/audio events. Important symbols: `lpe_audio_platdev_create()`, `lpe_audio_irq_init()`, `lpe_audio_detect()` for VLV/CHV HDaudio absence, `intel_lpe_audio_irq_handler()` forwarding via `generic_handle_irq()`, and `intel_lpe_audio_notify()` updating ELD/pipe/clock/DP flags plus amp mute state. Dependencies: PCI resources, platform device framework, Linux IRQ descriptors/chips, PM runtime, Intel audio registers, and `drm/intel/intel_lpe_audio.h` pdata layout. Integration role: compatibility shim so audio lives in ALSA while display keeps ownership of graphics MMIO and hotplug context. Risks/study notes: teardown comments call out a platform-device-model lifetime hazard; IRQ chip callbacks are empty because i915 only forwards; only Valleyview/Cherryview without detected HDaudio choose this path.
