# Research: sources/bpf-next/sound/soc/intel/avs/path.c

Source group: `group-004359-2087305650ab`
Grouped report: `Docs/researches/groups/group-004359-2087305650ab_research.md`

## `sources/bpf-next/sound/soc/intel/avs/path.c`
- Purpose: builds, binds, runs, pauses, resets, and destroys DSP processing paths from topology templates and PCM hardware params.
- Important symbols: template/path lookup helpers; NHLT/default gateway config selection via `avs_nhlt_config_or_default()`; module-type-specific creators like `avs_copier_create()`, `avs_peakvol_create()`, `avs_modext_create()`; conditional-path support (`avs_condpath_*`).
- Dependencies: topology objects from `topology.h`, IPC helpers from `messages.c`, control metadata from `control.h`, ACPI NHLT, ALSA DAPM/mixer structures, and driver helpers like `avs_dsp_init_module()` / `avs_dsp_create_pipeline()`.
- Integration role: this is the runtime bridge from parsed topology to concrete DSP pipelines/modules and inter-path bindings; PCM startup/trigger paths call into it heavily.
- Risks/study notes: creation/error unwinding is complex but explicit; path uniqueness is enforced per template owner while holding locks; external bindings depend on other paths already existing; mailbox-size checks guard several generated config payloads; probe modules are intentionally rejected when requested from topology.
