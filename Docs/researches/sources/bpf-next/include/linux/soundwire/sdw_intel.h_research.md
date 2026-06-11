# Research: sources/bpf-next/include/linux/soundwire/sdw_intel.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/soundwire/sdw_intel.h`
Intel-specific SoundWire header combining large SHIM/ALH/ACE register definitions with controller integration structures and callbacks. Important pieces are the hardware register macros, DSP-facing callback structs (`sdw_intel_ops`, `sdw_intel_hw_ops`), resource/context carriers (`sdw_intel_res`, `sdw_intel_ctx`), ACPI discovery info, and clock-stop quirk flags. Integration role is multi-stage: ACPI scan first, resource/context allocation next, then startup/interrupt handling coordinated with DSP/HDaudio subsystems. Risks/study notes: register spaces differ between cAVS/ACE generations, there is shared-SHIM locking (`shim_lock`, `eml_lock`), and multiple clock-stop/reset quirks can radically change suspend/resume semantics.
