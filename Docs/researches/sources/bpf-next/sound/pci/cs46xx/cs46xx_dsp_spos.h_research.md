# Research: sources/bpf-next/sound/pci/cs46xx/cs46xx_dsp_spos.h

Source group: `group-004241-e26350dfd8ab`
Grouped report: `Docs/researches/groups/group-004241-e26350dfd8ab_research.md`

## `sources/bpf-next/sound/pci/cs46xx/cs46xx_dsp_spos.h`
- Purpose: defines the driver’s DSP/SPOS metadata layer: symbol tables, module segments, SCB/task descriptors, PCM channel descriptors, and the top-level `dsp_spos_instance` runtime object.
- Important symbols/configuration: `SYMBOL_*` and `SEGTYPE_*` classify firmware symbols and segments; `DSP_SPOS_*` magic values are placeholder constants used when constructing DSP memory images; fixed limits like `DSP_MAX_PCM_CHANNELS`, `DSP_MAX_SCB_DESC`, and `DSP_MAX_TASK_DESC` cap runtime objects.
- Main runtime objects: `dsp_module_desc` stores loaded firmware module content and relocation metadata; `dsp_scb_descriptor` tracks host-visible SCB graph relationships and procfs state; `dsp_spos_instance` owns loaded modules, symbol cache, mixer/capture/SPDIF SCBs, and per-channel PCM bookkeeping.
- Dependencies/integration: depends on `cs46xx_dsp_scb_types.h` and `cs46xx_dsp_task_types.h`; consumed by `cs46xx_lib.c` and `dsp_spos.c` for firmware loading, DSP graph construction, mixer controls, and interrupt routing.
- Risks: many arrays are fixed-size and driver-managed manually; descriptor fields such as `deleted`, `updated`, `volume_set`, `sub_list_ptr`, and `next_scb_ptr` are mutable bookkeeping state with no structural validation.
- Study notes: this header is the control-plane schema for the new DSP path; reading `dsp_spos_instance` alongside `snd_cs46xx_start_dsp()`, `cs46xx_dsp_scb_and_task_init()`, and mixer/SPDIF helpers gives the clearest end-to-end picture.
