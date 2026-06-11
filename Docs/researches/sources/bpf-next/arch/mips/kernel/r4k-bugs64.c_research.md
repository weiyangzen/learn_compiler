# Research: sources/bpf-next/arch/mips/kernel/r4k-bugs64.c

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/r4k-bugs64.c`
Purpose: Boot-time detection of known R4000/R4400 64-bit CPU errata and validation of configured workarounds.

Important symbols/configuration: `check_mult_sh`, `check_daddi`, `check_daddiu`, `do_daddi_ov`, `check_bugs64_early`, `check_bugs64`, global `daddiu_bug`. Panic strings differentiate missing workaround configs.

Dependencies/integration: Installs temporary exception handler for overflow test, uses inline asm crafted to trigger errata, and is called from setup/final CPU init.

Risks: Extremely CPU-revision- and instruction-layout-sensitive; false negatives/positives would either miss broken silicon or panic healthy systems. Local IRQ disabling is used to isolate tests.

Study notes: This file is a good example of self-testing errata mitigation rather than unconditional workaround enabling.
