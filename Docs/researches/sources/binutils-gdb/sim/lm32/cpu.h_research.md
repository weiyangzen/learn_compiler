# Research: sources/binutils-gdb/sim/lm32/cpu.h

Source group: `group-000619-fd996f31d0fb`
Grouped report: `Docs/researches/groups/group-000619-fd996f31d0fb_research.md`

## `sources/binutils-gdb/sim/lm32/cpu.h`
Purpose: machine-generated LM32 CPU-family definition covering architectural state, argument-buffer layouts, extraction macros, and semantic support types.

Important symbols/configuration: `LM32BF_CPU_DATA` contains `h_pc`, `h_gr[32]`, `h_csr[32]`; accessor macros `GET_H_*`/`SET_H_*`; `union sem_fields` defines semantic operand layouts and PBB helper records; `struct argbuf` stores decoded instruction metadata, write-tracking, and operands; many `EXTRACT_IFMT_*` macros define bitfield decoding logic.

Dependencies: `cgen-engine.h` and the generated execution engine contracts (`IDESC`, `SCACHE`, tracing/profiling hooks).

Integration role: foundational generated ABI between decoder, semantic handlers, and main-loop code.

Risks: field layout is dense and macro-heavy; multiple semantic formats reuse the same storage structs, so mismatched `sfmt` selection would corrupt operand interpretation; direct bit-extraction macros embed ISA encoding assumptions.

Study notes: the extraction macros are useful for understanding LM32 instruction encodings without reading the opcode tables. PBB support fields in `union sem_fields` show this backend is generated with scache/basic-block execution enabled.
