# Research: sources/binutils-gdb/sim/ppc/acinclude.m4

Source group: `group-000635-96547bab9808`
Grouped report: `Docs/researches/groups/group-000635-96547bab9808_research.md`

## `sources/binutils-gdb/sim/ppc/acinclude.m4`
Autoconf macro fragment that defines many PowerPC simulator build knobs: target bitsize, decode mechanism, default/model selection, duplication of semantic functions, instruction-cache generation mode, jump/switch-table strategy, floating-point flavor, hardware components, SMP width, timebase, and endian XOR behavior. It mostly translates `--enable-sim-ppc-*` options into compiler flags or igen arguments such as `-DWITH_TARGET_WORD_BITSIZE`, `-T`, `-E`, `-I`, `-J`, and `-N`, then exposes them with `AC_SUBST`. Its integration role is build-time ABI shaping: choices here alter generated code shape, enabled hardware, word size, and instruction semantics. Study the defaults carefully, especially `sim_ppc_filter`, `sim_ppc_icache`, `sim_ppc_smp`, and float/Altivec/e500 selection, because they can silently change what simulator sources are compiled and what generated decoder rules apply.
