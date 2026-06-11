# Research: sources/binutils-gdb/gas/testsuite/gas/i386/tlsd.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/tlsd.s`
PIC-style function `fn` builds `%ebx` as GOT base, then demonstrates `TLSGD`, `TLSLDM`, and `DTPOFF` sequences for `foo`, `bar`, and hidden `baz`; role is end-to-end dynamic TLS model assembly; risk is GOT setup correctness and tolerance of interleaved ordinary instructions.
