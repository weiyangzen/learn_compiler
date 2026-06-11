# Research: sources/bpf-next/arch/m68k/68000/head.S

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/68000/head.S`
- Purpose: common early boot/startup path for 68000-core CPUs, including PLL setup, optional ROM/XIP relocation, BSS clearing, and initial stack/kernel entry.
- Important symbols/config: exported `_start`, `_rambase`, `_ramvec`, `_ramstart`, `_ramend`; `RAMEND` depends on `CONFIG_MEMORY_RESERVE`; conditional code covers `CONFIG_PILOT`, `CONFIG_INIT_LCD`, `CONFIG_ROMKERNEL`, `CONFIG_ROMFS_FS`, `CONFIG_RAMKERNEL`, and several CPU families.
- Dependencies: startup constants come from Kconfig (`CONFIG_RAMBASE`, `CONFIG_RAMSIZE`, `CONFIG_VECTORBASE`); optional `bootlogo_bits` is referenced directly for early LCD splash.
- Integration role: initializes boot-time RAM metadata consumed later by C code, copies init/data from ROM to RAM for XIP boots, optionally relocates ROMFS above BSS, then sets `sp` to `init_thread_union + THREAD_SIZE` and calls `start_kernel`.
- Risks/study notes: heavy use of hard-coded MMIO addresses and hand-written relocation logic. Early LCD setup differs between `CONFIG_PILOT` and non-Pilot paths. Any mismatch between linker symbols (`_etext`, `_sdata`, `__bss_start`, `__bss_stop`) and this code is fatal very early.
