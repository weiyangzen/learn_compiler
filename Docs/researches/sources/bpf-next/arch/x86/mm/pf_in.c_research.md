# Research: sources/bpf-next/arch/x86/mm/pf_in.c

Source group: `group-000950-2fe02443736a`
Grouped report: `Docs/researches/groups/group-000950-2fe02443736a_research.md`

## `sources/bpf-next/arch/x86/mm/pf_in.c`
Purpose: decodes a small subset of x86 instructions for the fault-injection / mmiotrace harness, classifying MMIO faulting instructions and extracting operand widths and values.

Important symbols/configuration:
- Opcode tables by architecture: `reg_rop`, `reg_wop`, `imm_wop`, width tables `rw8/rw32`, `mw8/mw16/mw32/mw64`.
- `struct prefix_bits`: tracks operand-size override, REX presence, and selected REX bits.
- `skip_prefix()`: consumes legacy prefixes and, on AMD64 builds, REX state.
- `get_ins_type()`: classifies instruction into `REG_READ`, `REG_WRITE`, `IMM_WRITE`, or `OTHERS`.
- Width/value extraction:
  - `get_ins_reg_width()`
  - `get_ins_mem_width()`
  - `get_ins_reg_val()`
  - `get_ins_imm_val()`
- Register mapping helpers: `get_reg_w8()`, `get_reg_w32()`.

Dependencies:
- `struct pt_regs` layout from `<linux/ptrace.h>`.
- Local API contract from `pf_in.h`.
- Architecture conditionals `__i386__` / `__amd64__`.

Integration role:
- Feeds higher-level MMIO tracing/fault logic with decoded access type, width, and source value for a narrow set of load/store encodings.

Risks:
- Decoder is intentionally incomplete; unknown opcodes log errors and return zero.
- Uses raw instruction-pointer dereferences and direct casts like `*(unsigned short *)addr`, so correctness assumes accessible instruction bytes and acceptable alignment semantics.
- ModRM/immediate parsing is partial; complex addressing/SIB cases are not visibly handled here.

Study notes:
- This is not a general x86 decoder. Treat it as a whitelist-based parser for mmiotrace-relevant instructions only.
- The architecture split mostly affects prefix handling and 64-bit register/operand width rules.
