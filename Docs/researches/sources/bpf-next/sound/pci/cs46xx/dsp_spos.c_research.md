# Research: sources/bpf-next/sound/pci/cs46xx/dsp_spos.c

Source group: `group-004241-e26350dfd8ab`
Grouped report: `Docs/researches/groups/group-004241-e26350dfd8ab_research.md`

## `sources/bpf-next/sound/pci/cs46xx/dsp_spos.c`
- Purpose: implements the new-DSP SPOS subsystem: module/symbol loading, code relocation into DSP memory, procfs inspection, SCB/task descriptor management, construction of the default DSP task graph, SPDIF/async graph control, and DSP-state resume.
- Important symbols/configuration: `shadow_and_reallocate_code()` rewrites relocatable “wide” DSP instructions based on the opcode set in `wide_opcodes`; `cs46xx_dsp_spos_create()` allocates large symbol/code/module tables; `cs46xx_dsp_load_module()` downloads parameter/sample/program segments into distinct DSP regions.
- Key graph-building path: `cs46xx_dsp_scb_and_task_init()` seeds `sposCB`, foreground/background task trees, the null SCB, timing master, codec in/out, mixers, writeback, vari-decimate, record mixer, rear/CLFE outputs, snoop, SPIO writer, and default SPDIF SRC path; `cs46xx_dsp_async_init()` adds async/SPDIF hyper-foreground SCBs.
- Dependencies/integration: uses constants and helper inlines from `dsp_spos.h`, descriptor types from `cs46xx_dsp_spos.h`, and hardware accessors from `cs46xx_lib.h`; `cs46xx_lib.c` calls into this file for module loading, runtime control toggles, procfs setup, and suspend/resume restoration.
- Risks: success depends on firmware symbol names matching hard-coded strings exactly; address maps and SCB initializers are largely magic constants; several failure paths return after partial construction without local rollback, so cleanup relies on later global destroy paths.
- Study notes: the file has two layers worth separating mentally: firmware-image management (`add_symbols`, relocation, segment download) and runtime graph management (`_map_scb`, `cs46xx_dsp_create_scb`, enable/disable SPDIF/capture). The procfs dumpers are also useful documentation because they reveal the live DSP memory layout the driver expects.
