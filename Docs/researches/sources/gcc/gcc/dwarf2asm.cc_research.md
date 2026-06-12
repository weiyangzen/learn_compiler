# Research: sources/gcc/gcc/dwarf2asm.cc

## Purpose
`dwarf2asm.cc` provides helper routines for emitting DWARF-related assembler fragments. It abstracts raw integer/data emission, symbol deltas and offsets, LEB128 encodings, encoded exception-handling pointers, and the indirection pool used to materialize shared constant addresses in object output.

## Important APIs/data structures
- Basic emitters:
  - `dw2_assemble_integer`
  - `dw2_asm_output_data_raw`
  - `dw2_asm_output_data`
  - `dw2_asm_output_delta`
  - `dw2_asm_output_offset`
  - `dw2_asm_output_pcrel`
  - `dw2_asm_output_addr`
  - `dw2_asm_output_addr_rtx`
  - `dw2_asm_output_nstring`
- Encoding helpers:
  - `size_of_uleb128`
  - `size_of_sleb128`
  - `size_of_encoded_value`
  - `eh_data_format_name`
  - `dw2_asm_output_data_uleb128[_raw]`
  - `dw2_asm_output_data_sleb128[_raw]`
  - `dw2_asm_output_symname_uleb128`
  - `dw2_asm_output_delta_uleb128`
- Indirection pool state:
  - `indirect_pool`: `hash_map<const char *, tree>` keyed by symbol names.
  - `dw2_const_labelno`: internal label counter.
  - `dw2_force_const_mem`
  - `dw2_output_indirect_constants`
  - helper `dw2_output_indirect_constant_1`.
- Encoded pointer emission: `dw2_asm_output_encoded_addr_rtx`.

## Control flow
Most functions are direct emitters that choose between target hooks/macros and generic fallbacks:

1. Data/address writers decide whether the target offers special assembler directives (`integer_asm_op`, `ASM_OUTPUT_DWARF_*`, `HAVE_AS_LEB128`) and otherwise synthesize output with generic RTL/assembler helpers.
2. `size_of_*` and `eh_data_format_name` provide metadata used by callers before emission.
3. `dw2_asm_output_encoded_addr_rtx` is the highest-level path: it computes the encoded size, handles alignment and null fast paths, gives target hooks first refusal, optionally rewrites indirect references through `dw2_force_const_mem`, then emits absolute/datarel/pcrel forms and optional debug comments.
4. `dw2_force_const_mem` interns symbol references into `indirect_pool`, creating either linkonce public names (`DW.ref.*`) or internal labels.
5. `dw2_output_indirect_constants` later drains that pool in sorted order and emits backing variables plus pointer initializers through `dw2_output_indirect_constant_1`.

## Dependencies
- Backend/assembly infrastructure: `varasm.h`, `output.h`, `target.h`, `tm_p.h`, `emit-rtl.h`.
- RTL/tree utilities: `rtl.h`, `tree.h`, `fold-const.h`, `stringpool.h`.
- DWARF contracts: `dwarf2asm.h`, `dwarf2.h`.
- Function/global state: `function.h`, `asm_out_file`, target macros such as `ASM_OUTPUT_DWARF_DELTA`, `ASM_MAYBE_OUTPUT_ENCODED_ADDR_RTX`, `ASM_OUTPUT_DWARF_PCREL`.

## Integration points
- Used by DWARF and EH generation code to emit sections in target-correct assembler syntax.
- Cooperates with target hooks/macros, so targets can override generic emission for relocations or special directives.
- Shares state with assembler output globals and later object emission via the indirect constant pool.
- The generated indirect constants intentionally avoid ASan redzones and section anchors to preserve ABI and relocation behavior.

## Risks
- Correctness is highly target-dependent; many paths rely on conditional macros and assembler capabilities, so small changes can break specific object formats.
- `dw2_assemble_integer` contains a special `-gdwarf64` workaround for 32-bit targets with relocations; this is easy to regress if generalized carelessly.
- LEB128 symbol-delta emitters assume assembler support and certain expression forms.
- The indirect constant pool uses global mutable state and delayed emission; ordering or duplication mistakes would affect relocations and COMDAT/linkonce behavior.
- Temporary suppression of sanitizers and section anchors in `dw2_output_indirect_constant_1` is intentional and ABI-sensitive.

## Test/build signals
- There are no selftests in this file; validation is primarily through successful target builds, assembler acceptance, and correct DWARF/EH behavior downstream.
- Numerous `gcc_assert`/`gcc_unreachable` checks guard impossible encodings, symbol expectations, and table invariants.
- The inclusion of `gt-dwarf2asm.h` indicates GCC GC integration, which is a build-time signal that the global pool state is tracked by the garbage collector.
