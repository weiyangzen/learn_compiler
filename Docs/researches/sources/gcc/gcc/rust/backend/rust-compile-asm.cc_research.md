# Research: sources/gcc/gcc/rust/backend/rust-compile-asm.cc

## Purpose
This file lowers Rust inline assembly HIR nodes into GCC `ASM_EXPR` trees. It supports both Rust `asm!` and LLVM-flavored inline asm expressions.

## Important APIs/Data Structures
- `chain_asm_operand()` builds GCC tree-list operands with textual constraints.
- `CompileAsm::tree_codegen_asm()` constructs a full `ASM_EXPR` using helper methods for template text, outputs, inputs, clobbers, and labels.
- `CompileLlvmAsm::construct_operands()` and `construct_clobbers()` assemble operand/clobber chains for LLVM asm.
- `get_out_expr()` and `get_in_expr()` interpret `HIR::InlineAsmOperand` variants to find expression operands.

## Control Flow
- For normal `asm!`, `tree_codegen_asm()` calls `asm_build_stmt()` with a five-element array, then sets GCC flags like `ASM_BASIC_P` and `ASM_INLINE_P`.
- Output and input builders iterate operands, pick supported expression-bearing variants, lower each with `CompileExpr::Compile`, and chain them with hardcoded register constraints.
- For LLVM asm, the file directly allocates `ASM_EXPR`, concatenates template strings, builds input/output/clobber lists, and returns the finished node.

## Dependencies
- Depends on `rust-compile-expr.h` for lowering embedded operand expressions.
- Uses GCC tree-building primitives such as `make_node(ASM_EXPR)`, `build_string`, and `build_tree_list`.
- Uses `GGC::ChainList` as the list-construction helper for GCC garbage-collected trees.

## Integration Points
- `rust-compile-expr.cc` emits the produced `ASM_EXPR` trees as statements for both inline asm forms.
- The file assumes backend helpers like `Backend::string_constant_expression` provide correctly typed string trees.
- HIR asm operand shapes and option flags must align with what this code recognizes.

## Risks
- Normal `asm!` clobbers and labels currently return `NULL_TREE`, so that part of the syntax is not really implemented.
- Input/output constraints are hardcoded to `"r"` and `"=r"`, which is much narrower than Rust asm’s full constraint surface.
- Several `TODO` comments explicitly question correctness and coverage, and `ASM_VOLATILE_P` is forced to `false` for normal asm.

## Test/Build Signals
- The code has no local semantic validation; malformed results are likely to fail in later GCC passes.
- Presence of multiple `TODO` comments around outputs, inputs, clobbers, and labels is a strong signal that feature completeness is not finished.
- Successful builds of code using both `asm!` and LLVM inline asm are the main integration signal for this file.
