# Research: sources/gcc/gcc/print-rtl-function.cc

## Purpose
This file prints a GCC RTL function in a structured, parseable, human-readable form. It adds block and edge annotations around the instruction chain so dumps preserve both linear RTL order and CFG structure.

## Important APIs/Data Structures
- `print_edge(FILE *outfile, edge e, bool from)`: prints `(edge-from ...)` or `(edge-to ...)` directives, including decoded edge flags from `cfg-flags.def`.
- `begin_any_block` / `end_any_block`: open and close `(block N ...)` sections around instruction ranges belonging to a `basic_block`.
- `can_have_basic_block_p(const rtx_insn *insn)`: filters out RTL kinds like `BARRIER` that do not meaningfully belong to a basic block.
- `print_any_param_name` and `print_param`: emit function parameter metadata, including `DECL_RTL` and `DECL_INCOMING_RTL`.
- `print_rtx_function(FILE *outfile, function *fn, bool compact)`: top-level entry point.
- Uses `rtx_writer` and `rtx_reuse_manager` from the RTL dumping layer to print individual RTL expressions and enable `reuse_rtx` support.

## Control Flow
`print_rtx_function` starts by constructing `rtx_reuse_manager` and `rtx_writer`, then preprocesses all instructions so later output can reuse repeated RTL nodes compactly.

It prints the function header using `lang_hooks.decl_printable_name(fn->decl, 1)`, then iterates `DECL_ARGUMENTS` to dump parameter metadata. After that it emits the `(insn-chain ...)` section by walking `get_insns()` linearly.

During the instruction walk, it computes the instruction's block membership with `BLOCK_FOR_INSN` when allowed by `can_have_basic_block_p`. Whenever the current block changes, it closes the previous block with successor edges and opens the new block with predecessor edges. Each instruction is then printed with `rtx_writer::print_rtl_single_with_indent`, using deeper indentation inside a block.

After the insn chain, the function prints a `(crtl ...)` section containing `crtl->return_rtx`, then closes the function form.

## Dependencies
- Includes core RTL and CFG headers: `rtl.h`, `basic-block.h`, `emit-rtl.h`, `print-rtl.h`, `function.h`, `predict.h`, `memmodel.h`.
- Uses tree/function metadata through `tree.h`, `langhooks.h`, and `varasm.h`.
- Consumes edge flag definitions from `cfg-flags.def`.

## Integration Points
- Intended for RTL dumping/debugging workflows that need a stable textual representation of a function body plus CFG annotations.
- The `compact` mode changes naming and register-printing policy, so downstream consumers can choose between verbosity and normalized compactness.
- `rtx_writer` integration means this file is a wrapper around the lower-level RTL pretty-printer rather than a fully separate printer.

## Risks
- Block boundaries are inferred from the linear instruction chain and `BLOCK_FOR_INSN`; unusual RTL states or malformed CFG/insn associations could produce misleading structure.
- Output format is intentionally parseable and comment-annotated, so small textual changes can break downstream tooling that scrapes dumps.
- `can_have_basic_block_p` assumes the relevant RTL format property (`GET_RTX_FORMAT(code)[2] == 'B'`) and asserts it, which makes this code sensitive to RTL schema invariants.

## Test/Build Signals
- No selftests are present in this file.
- Build-time signal is mainly compilation against RTL/CFG interfaces; correctness is likely validated indirectly by dump consumers and existing RTL dump workflows rather than local unit tests.
