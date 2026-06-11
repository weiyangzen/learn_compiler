# Research: sources/binutils-gdb/sim/iq2000/mloop.in

Source group: `group-000618-c66c546423f2`
Grouped report: `Docs/researches/groups/group-000618-c66c546423f2_research.md`

## `sources/binutils-gdb/sim/iq2000/mloop.in`
- Purpose: shell-template source for generating the simulator main execution loop (`mloop.c`) and engine header.
- Key symbols/config: `support` emits inline `extract` and `execute` helpers; `extract-simple/scache/pbb` define instruction fetch/decode paths; `full-exec-*` and `fast-exec-*` either include `sem-switch.c` or call `execute`; PBB mode handles CTI detection, delay slots, and likely-branch behavior.
- Dependencies/integration: parameterized with `@cpu@`; consumed by `genmloop.sh` via `local.mk`; interacts with CGEN macros like `SEM_SKIP_COMPILE`, `CGEN_TRACE_*`, `PROFILE_MODEL_P`.
- Risks: template logic assumes generated semantics and delay-slot attributes are coherent; branch-likely delay-slot handling is subtle and encoded in generator text rather than C source users usually read.
- Study notes: this file explains runtime control flow better than the generated output; focus on `extract`, `execute`, and the PBB branch/delay-slot handling.
