# Research: sources/gcc/libgcc/config/riscv/value-unwind.h

## Purpose
This header adds lazy DWARF unwind support for the RISC-V vector-length register value (`VLENB`) by computing it only when requested.

## Important APIs/Data Structures
- Inline helper `riscv_vlenb(void)`.
- Macro `DWARF_LAZY_REGISTER_VALUE(REGNO, VALUE)`.
- Uses `RISCV_DWARF_VLENB` as the special register number.

## Control Flow
- `riscv_vlenb` executes a raw CSR read encoded with `.insn 0xc2202573` to fetch VLENB into `a0`.
- `DWARF_LAZY_REGISTER_VALUE` checks the requested DWARF register number and, when it matches VLENB, stores the computed value and reports success.

## Dependencies
- Assumes the host is a vector-capable RISC-V system when this path is used.
- Depends on unwinder support for lazy register callbacks/macros.

## Integration Points
- Lets unwinding/debugging code materialize VLENB without forcing all contexts to execute vector instructions eagerly.

## Risks
- Executing the CSR read on a non-vector-enabled host would be unsafe, which is why the macro is explicitly lazy and conditional.

## Test/Build Signals
- Validation should include unwind/debug scenarios that request and do not request VLENB, confirming lazy evaluation works as intended.
