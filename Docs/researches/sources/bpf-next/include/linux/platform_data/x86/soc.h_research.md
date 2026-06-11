# Research: sources/bpf-next/include/linux/platform_data/x86/soc.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/x86/soc.h`
Purpose: Intel x86 SoC-detection helpers. Key symbols: macro-generated `soc_intel_is_{byt,cht,apl,glk,cml}()` using `x86_match_cpu()`, with non-x86 fallbacks returning `false`. Integration role is lightweight model detection for platform drivers. Risks/study: availability is compile-time gated by `CONFIG_X86`.
