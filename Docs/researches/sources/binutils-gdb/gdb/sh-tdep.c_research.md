# Research: sources/binutils-gdb/gdb/sh-tdep.c

Source group: `group-000353-8ef49a53913c`
Grouped report: `Docs/researches/groups/group-000353-8ef49a53913c_research.md`

## `sources/binutils-gdb/gdb/sh-tdep.c`
Purpose: primary Super-H architecture implementation for GDB: register naming/types, calling conventions, prologue/epilogue analysis, unwinding, corefile regset support, simulator register mapping, pseudo-register handling, and architecture initialization.

Important symbols: many register-name tables for SH variants; ABI selector `sh_active_calling_convention`; prologue analyzers/macros such as `IS_PUSH`, `IS_STS`, `sh_analyze_prologue`, and `sh_skip_prologue`; return-value and dummy-call machinery split into FPU/non-FPU paths; pseudo-register support for banked, double, and vector registers; `sh_frame_cache`, `sh_frame_unwind`, `sh_stub_unwind`; corefile regset helpers; `sh_gdbarch_init` as the main per-`bfd_mach_*` architecture constructor.

Dependencies: broad GDB architecture stack: frames, DWARF, regcache, regset, simulator register numbering, ELF/SH ABI headers, solib support, CLI command registration.

Integration role: this is the central SH target description. OSABI files layer on top of it by filling `sh_gdbarch_tdep` maps and adding Linux/BSD-specific behavior.

Risks: large amount of hard-coded instruction decoding and ABI knowledge; behavior varies significantly by `bfd_arch_info->mach`; several conventions are compiler-specific (`gcc` vs `renesas`) and partly controlled by user setting; pseudo-register conversion on little-endian SH4 is subtle due to mixed byte/word ordering.

Study notes: break reading into subsystems: register model, call ABI, unwinding, and `gdbarch` setup. The switch in `sh_gdbarch_init` is the best roadmap for variant-specific behavior.
