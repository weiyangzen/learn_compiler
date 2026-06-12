# Research: sources/gcc/gcc/config/arc/arc-protos.h

## Purpose
This header is the main declaration surface for ARC backend helpers. It exposes the functions used by ARC machine descriptions, target hooks, prologue/epilogue logic, hazard handling, PIC/address validation, atomic expansion, and the custom pass pipeline.

## Important APIs/Data Structures
- Under `#ifdef RTX_CODE`, it declares pattern-facing helpers such as `arc_select_cc_mode`, `gen_compare_reg`, shift splitters, operand printers, compare-and-swap expanders, reload helpers, and hazard analyzers.
- Non-`RTX_CODE` declarations expose file/section and high-level backend hooks like `arc_asm_output_aligned_decl_local`, `arc_return_addr_rtx`, `arc_expand_prologue`, `arc_expand_epilogue`, `arc_file_end`, and `arc_cpu_cpp_builtins`.
- Pass integration appears through `rtl_opt_pass * make_pass_arc_predicate_delay_insns(gcc::context *ctxt)`.

## Control Flow
- Machine-description `.md` files and ARC implementation units include this header to call the declared helpers during expand, reload, scheduling, final emission, and pass construction.
- Conditional compilation around `RTX_CODE` keeps pure host-side compilation contexts from seeing RTL-only declarations unnecessarily.

## Dependencies
- Depends on GCC RTL types such as `rtx`, `rtx_insn`, `machine_mode`, `tree`, and `cpp_reader`.
- Relies on matching definitions across ARC implementation files; this header itself contains no logic.

## Integration Points
- Serves as the glue between declarative machine descriptions and imperative ARC backend code.
- The breadth of declarations shows how many compiler stages the ARC target customizes: preprocessing, expansion, reload, scheduling, epilogue generation, EH, and final assembly emission.

## Risks
- Prototype drift is a real risk because many declarations are consumed from generated or macro-heavy code paths where type mismatches may surface only in specific build configurations.
- The `RTX_CODE` split means include context matters; moving declarations across that boundary can break non-RTL translation units.
- Several helpers encode subtle code-generation invariants, especially around hazards, PIC, and short/long instruction selection.

## Test/Build Signals
- Successful compilation of ARC backend implementation files and machine-description generated code is the primary structural check.
- Behavioral coverage should include prologue/epilogue generation, hazard-sensitive scheduling, PIC calls, atomic operations, EH return, and ARC-specific predefined macros.
