# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6dsp-errno.h

Source group: `group-004378-ba17b8ea4a73`
Grouped report: `Docs/researches/groups/group-004378-ba17b8ea4a73_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6dsp-errno.h`
- Purpose: numeric ADSP error-code definitions used when APR/GPR services report DSP-side failures.
- Important symbols/config: `ADSP_EOK`, `ADSP_EUNSUPPORTED`, `ADSP_ENOTREADY`, `ADSP_ENOMEMORY`, and the rest of the DSP status namespace.
- Dependencies: generic kernel headers only.
- Integration role: lets service drivers compare raw DSP return codes and adapt feature probing or error logging.
- Risks: header is definition-only; behavior depends on all callers preserving raw DSP status values instead of collapsing them too early.
- Study notes: feature probing in `q6core.c` explicitly checks `ADSP_EUNSUPPORTED`.
