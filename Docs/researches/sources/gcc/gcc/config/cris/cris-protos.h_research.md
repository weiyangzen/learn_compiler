# Research: sources/gcc/gcc/config/cris/cris-protos.h

## Purpose
This header is the function-declaration contract for the CRIS backend. It collects the externally shared entry points that other CRIS source files, target headers, and generated machine-description code rely on.

## Important APIs/Data Structures
The file declares a broad API surface. Important groups include condition-code and addressing helpers such as `cris_select_cc_mode`, `cris_legitimate_address_p`, `cris_base_p`, and `cris_reduce_compare`; prologue/epilogue hooks such as `cris_expand_prologue`, `cris_expand_epilogue`, and `cris_expand_return`; assembly emitters such as `cris_asm_output_symbol_ref`, `cris_asm_output_case_end`, `cris_asm_output_label_ref`, and `cris_asm_output_ident`; expansion helpers such as `cris_split_movdx`, `cris_emit_movem_store`, and `cris_init_expanders`; and pass integration through `make_pass_cris_postdbr_cmpelim`.

The `#ifdef RTX_CODE` block is significant: it hides RTL-dependent prototypes unless the including translation unit has already pulled in GCC RTL definitions. There is also a compatibility macro, `#define cris_splittable_constant_p cris_split_constant`.

## Control Flow
This header does not implement behavior, but it shapes build-time and runtime control flow by naming the functions other CRIS components call. For example, `cris.h` uses `cris_select_cc_mode` and `cris_init_expanders`, machine-description patterns call helpers declared here, and the pass manager reaches `make_pass_cris_postdbr_cmpelim` through the declaration published here.

## Dependencies
It depends on GCC RTL types such as `rtx`, `rtx_insn`, `machine_mode`, `HOST_WIDE_INT`, and `rtl_opt_pass`, plus `cpp_reader` for pragma handling. The actual implementations live in `cris.cc`, and target macros in `cris.h` reference several of these prototypes directly.

## Integration Points
`cris.cc`, `cris.h`, `cris.md`, and `cris-passes.def` all converge on this header. It is the typed interface that keeps generated machine-description code and handwritten backend code consistent. The pass declaration at the bottom is the link between the target pass table and the implementation object file.

## Risks
Header drift is the main risk: if prototypes, default arguments, or RTL type usage stop matching `cris.cc`, failures can range from compile errors to subtler C++ overload mismatches. The `RTX_CODE` gating also makes include order important. Because this header spans many backend subsystems, changes here can ripple widely.

## Test/Build Signals
The declarations are referenced directly in `cris.cc`, `cris.h`, and machine-description paths observed in the subset. Problems generally surface as compiler build failures, unresolved symbols, or machine-description compilation errors rather than standalone tests. The presence of `make_pass_cris_postdbr_cmpelim` also ties this header to the pass insertion performed by `cris-passes.def`.
