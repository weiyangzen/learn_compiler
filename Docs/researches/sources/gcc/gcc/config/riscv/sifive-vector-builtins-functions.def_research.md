# Research: sources/gcc/gcc/config/riscv/sifive-vector-builtins-functions.def

## Purpose
This definition table enumerates the public SiFive custom vector builtin families, their operand shapes, predication policies, operand signatures, and required ISA extensions for GCC's generator macros.

## Important APIs/Data Structures
- Repeated `DEF_RVV_FUNCTION(NAME, SHAPE, PREDS, OPS_INFO)` entries are the core data structure.
- `REQUIRED_EXTENSIONS` blocks partition the table by extension requirement: `XSFVQMACCQOQ_EXT`, `XSFVQMACCDOD_EXT`, `XSFVFNRCLIPXFQF_EXT`, and `XSFVCP_EXT`.
- Key builtin families:
  - `sf_vqmacc`, `sf_vqmaccu`, `sf_vqmaccsu`, `sf_vqmaccus`
  - `sf_vfnrclip_x_f_qf`, `sf_vfnrclip_xu_f_qf`
  - `sf_vc` with many operand-shape variants and both `sf_vcix_se` and `sf_vcix` shapes

## Control Flow
- There is no runtime control flow; this file is declarative input to macro expansion.
- Generation flow is structured by redefining `REQUIRED_EXTENSIONS`, invoking `DEF_RVV_FUNCTION` repeatedly, then `#undef`-ing the temporary macro.
- Consumers include this file with different `DEF_RVV_FUNCTION` definitions to build registries, enums, metadata tables, or declarations.

## Dependencies
- Depends on the generic RVV builtin generator convention for `DEF_RVV_FUNCTION`.
- References operand-shape names, predication-set names, and operand-signature names that must exist elsewhere in the vector builtin framework.
- Must stay aligned with the implementation classes exported from `sifive-vector-builtins-bases.{h,cc}`.

## Integration Points
- Serves as source-of-truth metadata for SiFive custom builtin registration.
- The `NAME` field links directly to `bases::` function_base objects and to public intrinsic naming.
- Extension blocks control when a builtin becomes available under target feature selection.

## Risks
- Table drift against the implementation layer is the main risk: unsupported shapes or missing base handlers cause registration or expansion failures.
- Required-extension mistakes can surface builtins under the wrong `-march` or hide valid ones.
- The dense `sf_vc` matrix is especially error-prone because many entries differ only by subtle operand signature changes.

## Test/Build Signals
- Generator compile failures occur if any referenced shape/predication/ops symbol disappears.
- Intrinsic availability tests across feature combinations are the best validation that `REQUIRED_EXTENSIONS` and table coverage are correct.
- Codegen tests for each family confirm that table entries map to working base implementations.
