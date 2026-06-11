# Research: sources/bpf-next/scripts/gen-crc-consts.py

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/gen-crc-consts.py`
- Purpose: generates C constants/tables for CRC implementations, including slice-by-N tables and carryless-multiply constants for RISC-V and x86.
- Important symbols: polynomial helpers `clmul()`, `div()`, `reduce()`, `bitreflect()`, `fmt_poly()`. `CrcVariant` normalizes generator polynomials into `G(x)` with the top bit restored and optionally reflected for LSB-first CRCs.
- Output modes: `gen_slicebyN_tables()`, `gen_riscv_clmul_consts()`, and `gen_x86_pclmul_consts()` are selected from CLI `CONSTS_TYPE`. The x86 path computes fold constants for fixed distances plus Barrett reduction constants; the RISC-V path emits constants parameterized by 32/64-bit word size.
- Dependencies/integration: standalone Python 3 script printing C declarations/macros to stdout; consumers are expected to redirect the generated code into kernel sources or generated headers.
- Risks/study notes: input parsing is strict and mostly assert-based. The x86 LSB-first logic has subtle polynomial adjustments for instruction bit numbering and for reusing constants during final reduction; that is the main place to study if generated values look non-intuitive.
