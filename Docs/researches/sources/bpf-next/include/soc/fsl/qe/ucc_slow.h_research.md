# Research: sources/bpf-next/include/soc/fsl/qe/ucc_slow.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/fsl/qe/ucc_slow.h`
Parallel to `ucc_fast.h` but for slow UCCs. It defines BD status bits, alignment/PRAM sizing rules, slow-channel mode/CRC/oversampling/encoding/diagnostic enums, config `ucc_slow_info`, runtime `ucc_slow_private`, and lifecycle/control APIs such as `ucc_slow_init`, enable/disable, graceful/forced stop, and restart.

Integration role is serial-oriented QE channels such as UART/BISYNC/QMC-style use. Risks are heavy flag overloading in BD status words and dependence on MURAM-resident PRAM/BD rings. Study note: the `protocol` field in `ucc_slow_info` ties this header back to QE command protocol values rather than inventing new ones.
