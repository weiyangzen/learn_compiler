# Research: sources/bpf-next/drivers/hwmon/hwmon-vid.c

Source group: `group-001884-b9e28aaead2b`
Grouped report: `Docs/researches/groups/group-001884-b9e28aaead2b_research.md`

## `sources/bpf-next/drivers/hwmon/hwmon-vid.c`
Purpose: shared helper library for converting CPU VID register encodings to millivolt values and, on x86, auto-detecting which VRM/VRD table applies to the current CPU.

Important symbols/configuration: `vid_from_reg()` implements multiple Intel/AMD/Centaur VID tables keyed by `vrm`; `struct vrm_model` plus `vrm_models[]` map x86 vendor/family/model/stepping to a VRM type; `vid_which_vrm()` queries `cpu_data(0)` and resolves VIA model-D specially through `get_via_model_d_vrm()` using MSRs.

Dependencies/integration: exported symbols consumed by hwmon chip drivers such as `gl520sm`. X86-specific logic is compiled under `CONFIG_X86`; non-x86 builds export a stub `vid_which_vrm()` that always returns 0.

Risks: voltage tables are hand-coded and hardware-era-specific, so maintenance is largely about preserving historical correctness. Unsupported VRM types degrade to logged warnings and zero voltage. The VIA special case depends on precise MSR semantics.

Study notes: this file is infrastructure, not a device driver. The two APIs to remember are `vid_from_reg()` for scaling and `vid_which_vrm()` for platform detection.
