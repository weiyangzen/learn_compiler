# Research: sources/bpf-next/arch/powerpc/platforms/powermac/sleep.S

Source group: `group-000845-33aa4380c44b`
Grouped report: `Docs/researches/groups/group-000845-33aa4380c44b_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powermac/sleep.S`
- Purpose: PPC32 low-level sleep entry/resume code for PowerBook/Core99-class machines, including CPU state save, wake-vector installation, cache shutdown, and post-ROM resume reconstruction.
- Important symbols/config: `low_sleep_handler`, `low_cpu_offline_self`, `core99_wake_up`, `grackle_wake_up`, and the `sleep_storage` save area with fixed offsets `SL_*`. Compiled only for `CONFIG_PPC_BOOK3S_32`; gated by `CONFIG_PM`, `CONFIG_CPU_FREQ_PMAC`, or hotplug/offline support.
- Dependencies: cache helpers from `cache.S` (`flush_disable_caches`), CPU setup helpers (`__save_cpu_setup`, `__restore_cpu_setup`, `__inval_enable_L1`, `load_segment_registers`), BAT/MMU feature fixups, and ROM wakeup conventions.
- Integration role: `low_sleep_handler` is the last-stage CPU path invoked near PMU sleep; it saves architectural state, programs firmware-visible wake vectors at physical `0`/`4` and `0x80`/`0x84`, powers the core down, then resumes through firmware into `core99_wake_up` or `grackle_wake_up`.
- Risks: entirely architecture- and firmware-convention-dependent. Wrong BAT/TB/MSR restore ordering can wedge resume irrecoverably. The infinite sleep loop after setting `MSR_POW` intentionally tolerates spurious wakeups; altering it is dangerous.
- Study notes: the file is split cleanly into suspend save/setup, sleep entry, and resume restore. The distinction between Core99 wake vector format and older Grackle/Wallstreet format is central.
