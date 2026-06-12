# Research: sources/gcc/gcc/config/visium/elf.h

## Purpose
This small header enables ELF/DWARF frame-unwinding conventions for the Visium target.

## Important APIs/data structures
- `INCOMING_FRAME_SP_OFFSET`
- `INCOMING_RETURN_ADDR_RTX`
- `DWARF_FRAME_REGNUM`
- `DWARF_FRAME_RETURN_COLUMN`

## Control flow
- The file supplies unwind-related macros consumed by generic DWARF frame generation.
- It states that the incoming stack pointer offset is zero, the return address lives in `LINK_REGNUM`, and DWARF register numbering matches hardware register numbering directly.

## Dependencies
- Depends on generic GCC unwind infrastructure, `Pmode`, `LINK_REGNUM`, and `gen_rtx_REG`.
- Assumes the Visium backend uses the same register numbering for DWARF and RTL.

## Integration points
- Pairs with Visium prologue/epilogue code declared in `visium-protos.h`.
- Influences debugger and exception-unwinding metadata rather than instruction selection.

## Risks
- A wrong return-column or incoming-return-address definition breaks unwinding without necessarily breaking code generation.
- Because the file is tiny, its ABI importance is easy to underestimate.

## Test/build signals
- Build-time checking is limited to macro validity.
- Practical validation should inspect emitted DWARF CFI and unwinding behavior for Visium ELF targets.
