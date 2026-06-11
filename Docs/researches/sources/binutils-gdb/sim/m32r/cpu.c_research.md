# Research: sources/binutils-gdb/sim/m32r/cpu.c

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/m32r/cpu.c`
Machine-generated accessor layer for M32R CPU state. It exposes typed get/set functions for `h_pc`, general registers, control registers, accumulator, condition bit, PSW, backup PSWs, and lock state, mostly via `CPU(...)`, `GET_H_*`, and `SET_H_*` macros from `sim-main.h`. Integration role is to provide uniform callback targets for libsim/CGEN register access. Study note: this file contains no policy, only state plumbing, so architectural bugs will usually be elsewhere unless register aliasing itself is wrong.
