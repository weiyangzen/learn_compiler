# Research: sources/binutils-gdb/sim/m32r/mloop.in

Source group: `group-000622-08ee947958c3`
Grouped report: `Docs/researches/groups/group-000622-08ee947958c3_research.md`

## `sources/binutils-gdb/sim/m32r/mloop.in`
Purpose: shell template that CGEN uses to generate the main execution loop for the base `m32r` core.

Important symbols/configuration: `extract16`/`extract32` call `@cpu@_decode` and `@cpu@_fill_argbuf`; `execute` wraps semantic dispatch, tracing, and profiling-model hooks. `xextract-simple`/`xextract-scache` fetch instructions and reject true parallel execution for base m32r. `xextract-pbb` compiles instruction blocks into scache entries, stopping at CTIs and using `SET_CTI_VPC`/`SET_INSN_COUNT`. A 32-bit instruction is identified by `(SI) insn < 0`.

Dependencies: instantiated by build rules in `local.mk`, includes generated `sem-switch.c` in exec variants, and depends on generated decode/fill_argbuf APIs.

Integration role: this template defines how fetched instruction words are grouped, decoded, traced, profiled, and handed to semantics for the non-parallel core.

Risks: instruction-width detection depends on sign bit conventions of the encoded word. Parallel handling is intentionally illegal except for parallel nops, and error signaling differs between simple extraction (`sim_engine_illegal_insn`) and PBB (`sim_engine_invalid_insn`). The template mixes simulator control flow with code-generation metasyntax, which makes debugging generated loops harder.

Study notes: this is the right file to understand the simulator’s “serial” fetch/decode/execute contract before reading the more complex parallel-capable `mloopx.in`/`mloop2.in`.
