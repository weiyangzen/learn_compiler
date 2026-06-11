# Research: sources/bpf-next/arch/arm/kernel/xscale-cp0.c

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/kernel/xscale-cp0.c`
Handles XScale CP0/CP1 coprocessor detection and context switching for either the DSP accumulator or iWMMXt. It probes coprocessor access via `xscale_cp_access_read/write()`, distinguishes iWMMXt with `cpu_has_iwmmxt()`, registers either `dsp_notifier_block` or `iwmmxt_notifier_block`, and updates `elf_hwcap`; `CONFIG_IWMMXT` controls whether iWMMXt gets real support or only a warning. Integration role is lazy/non-lazy coprocessor state management on XScale-family CPUs; risks are hardware-specific probing side effects and split behavior depending on kernel config.
