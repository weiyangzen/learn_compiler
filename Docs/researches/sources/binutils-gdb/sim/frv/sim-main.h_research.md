# Research: sources/binutils-gdb/sim/frv/sim-main.h

Source group: `group-000616-24de944a634b`
Grouped report: `Docs/researches/groups/group-000616-24de944a634b_research.md`

## `sources/binutils-gdb/sim/frv/sim-main.h`
- Purpose: central FR-V simulator header layering FR-V-specific CPU state and hooks onto the shared sim core.
- Important symbols/config: `WITH_SCACHE_PBB` hard-disables mixed scache/PBB mode; `SIM_ENGINE_HALT_HOOK` maps to `frv_sim_engine_halt_hook`; `SIM_CLOSE_HOOK` maps to `frv_sim_close`; `SIM_CORE_SIGNAL` is overridden to `frv_core_signal`; default memory size is `0x800000`.
- Important state: `struct frv_sim_cpu` conditionally exposes FR-V CPU-private fields when `WANT_CPU_FRVBF` is set, including `FRVBF_CPU_DATA`, register control, VLIW state, instruction/data caches, profiling state, debug state, load/store tracking fields, and cached ELF flags.
- Dependencies: pulls in FR-V opcode/arch/register/cache/profile headers plus CGEN support; most access is via macros like `CPU_REGISTER_CONTROL`, `CPU_INSN_CACHE`, `CPU_ELF_FLAGS`.
- Integration role: this header is the ABI contract between generic sim code and FR-V-specific implementation files. The conditional layout warning in the comment is important: not all translation units see the same struct members.
- Risks: conditional struct layout is fragile; code that assumes full `struct frv_sim_cpu` visibility without `WANT_CPU_FRVBF` can mis-size or mis-access fields. Macro-heavy access also hides side effects and type expectations.
- Study notes: track where `CPU_LOAD_*`, `CPU_RSTR_INVALIDATE`, and `CPU_DEBUG_STATE` are consumed; they are key to FR-V exception recovery and debug return behavior.
