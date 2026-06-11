# Research: sources/bpf-next/arch/arc/include/asm/dsp-impl.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/dsp-impl.h`
DSP save/restore and configuration glue for both asm and C. Assembly macros handle early DSP disable and IRQ-time save/restore of `DSP_CTRL`; C helpers implement context-switch AUX register swapping via `aex`, probe hardware presence via BCR reads, and validate Kconfig selections with `CHK_OPT_*`. Dependencies include `dsp.h`, `asserts.h`, `switch_to.h`, and many config options. Risks: save/restore coverage changes materially with `CONFIG_ARC_DSP_*`, so context-switch and interrupt behavior is config-sensitive.
