# Research: sources/bpf-next/arch/mips/include/asm/sibyte/board.h

Source group: `group-000783-9906947efe4a`
Grouped report: `Docs/researches/groups/group-000783-9906947efe4a_research.md`

## `sources/bpf-next/arch/mips/include/asm/sibyte/board.h`
- Purpose: board-selection shim that includes the right board header and exposes a common `setleds` interface for C and assembly.
- Important symbols: conditional includes for `swarm.h`, `sentosa.h`, `bigsur.h`; `swarm_setup(void)`; assembly macro `setleds(...)`; C `setleds(char *str)` declaration or no-op fallback.
- Dependencies: entirely Kconfig-driven through `CONFIG_SIBYTE_*` symbols and board-specific headers that define `LEDS_PHYS`.
- Integration role: a single include point for platform code that wants board capabilities without knowing the concrete board header.
- Risks/study notes: the `setleds` API exists only when `LEDS_PHYS` is defined; otherwise it silently compiles to nothing, so callers cannot assume LED output is always present.
