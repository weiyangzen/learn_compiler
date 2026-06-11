# Research: sources/binutils-gdb/gas/config/rx-defs.h

Source group: `group-000174-e2006f0ecffe`
Grouped report: `Docs/researches/groups/group-000174-e2006f0ecffe_research.md`

## `sources/binutils-gdb/gas/config/rx-defs.h`
Analogous to `rl78-defs.h`, this header defines the RX assembler’s internal parser/encoder interface: relocation interpretation constants (`RXREL_*`), relaxation kinds, CPU-type enum (`RX600`..`RXV3FPU`), global register selections (`rx_pid_register`, `rx_gp_register`), and parser/emitter hooks (`rx_base*`, `rx_op`, `rx_bfield`, relax/link-relax helpers, string-insn tracking, `rx_post`). It integrates RX grammar, encoding, and relaxation decisions across the parser and target backend. Risks are interface drift and mode coupling: CPU selection and relocation-kind integers are consumed across modules, so mismatches will manifest as wrong encodings rather than obvious compile failures.
