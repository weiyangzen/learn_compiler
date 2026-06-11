# Research: sources/bpf-next/arch/parisc/include/asm/delay.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/delay.h`
Busy-wait delay support: inline `__delay`, external calibrated `__udelay`, and a guarded `udelay()` wrapper that rejects huge compile-time constants. Its correctness depends on out-of-line calibration logic not shown here.
