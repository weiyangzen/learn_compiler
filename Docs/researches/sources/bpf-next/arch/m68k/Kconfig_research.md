# Research: sources/bpf-next/arch/m68k/Kconfig

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/Kconfig`
- Purpose: root architecture Kconfig for m68k CPU, MMU, platform, and generic capability selection.
- Important symbols/config: `config M68K` selects numerous generic kernel capabilities; `HZ` defaults to `1000` for `CLEOPATRA` else `100`; `MMU`, `MMU_MOTOROLA`, `MMU_COLDFIRE`, and `MMU_SUN3` define paging families; non-MMU builds expose `PM`.
- Dependencies: sources `Kconfig.cpu`, `Kconfig.machine`, `Kconfig.bus`, and `Kconfig.devices`.
- Integration role: drives compile-time selection seen throughout this subset, including non-MMU assumptions in `arch/m68k/68000/*`.
- Risks/study notes: many arch-wide `select`s affect ABI/build behavior indirectly (`ARCH_NO_PREEMPT`, `UACCESS_MEMCPY`, ELF relocation mode). Non-MMU vs MMU split is fundamental for entry code, toolchain flags, and available subsystems.
