# Research: sources/binutils-gdb/sim/testsuite/mips/mips32-dsp.s

Source group: `group-000664-248be0d37ef2`
Grouped report: `Docs/researches/groups/group-000664-248be0d37ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/mips/mips32-dsp.s`

- **Purpose:** GNU simulator regression test for the MIPS32 DSP ASE on `mips32r2`/`mips64r2`. It assembles with `-mdsp`, links at `0x80010000`, runs under the simulator, and is expected to print `pass`. The file is a large table-driven assembly test program covering arithmetic, saturation, packing/unpacking, shifts, comparisons, accumulator/extract operations, DSP control register access, memory loads, and `bposge32`.

- **Important symbols/configuration:** The harness metadata is in comments (`# mach`, `#as`, `#ld`, `#output`). `.include "testutils.inc"` and `.include "utils-dsp.inc"` provide the test framework and DSP-specific macros; their bodies are not visible here, so the file should be read as macro-driven test data plus a thin control shell. `setup` initializes the runtime, `.set noreorder` prevents assembler instruction reordering, and `DIAG` is the entry-like test body. `writemsg` emits numbered progress markers. `pass` terminates successfully. Local data fixtures `mydata`, `myhdata`, and `mywdata` back the `lbux`, `lhx`, and `lwx` cases.

- **Dependencies:** This file depends heavily on macro families such as `dspck_dstio`, `dspck_dsti`, `dspck_dsio`, `dspck_astio`, `dspck_atsaio`, `dspck_load`, `dspck_bposge32`, `dspck_wrdsp`, and `dspck_rddsp`. From call shapes alone, these macros appear to encode operands, expected results, and expected DSP status/control bits. It also depends on the simulator/assembler supporting DSP ASE mnemonics like `addq.ph`, `precrq_rs.ph.w`, `extpdpv`, `mthlip`, and `wrdsp`.

- **Integration role:** This is a conformance-style simulator test, not library code. Its value is broad opcode coverage with explicit expected outputs for edge cases: zero inputs, signed/unsigned boundaries, overflow/saturation behavior, rounding variants, accumulator extraction, and DSP status flag effects. The numbering `[1]` through `[103]` makes failures easier to localize in automated test logs.

- **Risks / maintenance concerns:** Much of the semantic meaning is hidden in opaque macro names and positional hex arguments, so reviewability is low without the included `.inc` files. Expected DSP flag values such as `0x100000`, `0x400000`, `0xf0000`, `0x2000`, and masks used by `wrdsp`/`rddsp` are easy to misread or transpose. The file mixes instruction families, immediate forms, variable forms, and accumulator stateful operations in one monolith; a single harness bug could affect many cases. The `extr*` test calls are especially dense because 64-bit accumulator-like inputs are written as adjacent words in macro arguments, which is easy to parse incorrectly.

- **Study notes:** Read this as a catalog of DSP ASE behaviors grouped by operation family: lane-wise add/subtract with and without saturation, byte/halfword pack/unpack and compare/select, shifts with rounding, multiply-accumulate forms (`dp*`, `maq*`, `mulsaq*`), accumulator extraction (`extr*`, `extp*`, `shilo`), and DSP control register interaction (`wrdsp`, `rddsp`, `bposge32`). The suffixes are important: `_s` usually signals saturation, `_r` rounding, `_rs` rounded+saturated style behavior, `v` variable shift/extract count, and `qbl/qbr/phl/phr` indicate subword selection. The memory-load tail section validates DSP addressing/load instructions with explicit in-file test data rather than external fixtures.
