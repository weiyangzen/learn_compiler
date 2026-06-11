# Research: sources/bpf-next/sound/soc/fsl/fsl_asrc_common.h

Source group: `group-004352-527924e877a5`
Grouped report: `Docs/researches/groups/group-004352-527924e877a5_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_asrc_common.h`
- Purpose: shared public-internal header for ASRC core, DMA PCM glue, and M2M converter. It defines the common runtime objects and exported hooks between modules.
- Important symbols: direction macros `IN`/`OUT`; `enum asrc_pair_index`; `struct fsl_asrc_pair` for per-context DMA/conversion state; `struct fsl_asrc` for device-wide state plus function-pointer vtable; exported prototypes `fsl_asrc_m2m_init/exit/resume/suspend` and external `fsl_asrc_component`.
- Dependencies: Linux DMA/ALSA types and `imx_dma_data`; included by `fsl_asrc_dma.c`, `fsl_asrc_m2m.c`, and `fsl_asrc.h`.
- Integration role: decouples the hardware core from transport/front-end implementations. `fsl_asrc.c` fills function pointers in `struct fsl_asrc`; the DMA PCM and M2M modules call them without needing direct register knowledge.
- Risks: this header exposes a large mutable cross-module object with many optional callbacks, so lifecycle mistakes are possible; `PAIR_CTX_NUM` is 4 while most logic in the visible core only handles A/B/C, so pair D needs care in other code.
- Study notes: read `struct fsl_asrc` as the interface boundary for the subsystem; most cross-file control flow goes through its function pointers.
