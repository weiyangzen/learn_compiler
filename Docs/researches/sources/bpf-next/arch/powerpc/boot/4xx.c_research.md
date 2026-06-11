# Research: sources/bpf-next/arch/powerpc/boot/4xx.c

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/powerpc/boot/4xx.c`
Shared 4xx/44x boot-wrapper hardware fixup library. It computes RAM size from SDRAM/Denali/MQ controller registers, applies 440-family errata, resets via DBCR, quiesces Ethernet/MAL, populates EBC ranges into the FDT, and computes several families of CPU/PLB/OPB/EBC/UART clocks from DCR/SDR/CPR PLL state.

Dependencies are boot-wrapper device tree helpers, DCR/SDR register macros, PVR reads, and board-specific hardware layout assumptions. Integration role: reused by 4xx platform wrappers to convert firmware state into corrected FDT memory/clock/device metadata before booting the kernel. Risks/study points: multiple code paths are tightly coupled to exact register encodings and board-model quirks; several routines `fatal()` on inconsistent controller values.
