# Research: sources/binutils-gdb/sim/testsuite/h8300/not.s

Source group: `group-000662-dbbe3d1d868d`
Grouped report: `Docs/researches/groups/group-000662-dbbe3d1d868d_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/not.s`
This file covers `not.b`, `not.w`, and `not.l` on registers and, for H8SX, a large set of memory/addressing forms. The fixtures mirror `neg.s`, and the `;;;` comments document expected encodings, but several register-form sections still carry `fixme` notes and skip CCR verification, while the memory-form sections do validate CCR/result behavior. It is useful both as simulator regression and as an addressing-mode checklist; the main risk is incomplete CCR coverage plus copy/paste-heavy structure that makes small maintenance mistakes easy.
