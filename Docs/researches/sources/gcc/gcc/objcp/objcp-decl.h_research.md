# Research: sources/gcc/gcc/objcp/objcp-decl.h

## Purpose
This header defines the Objective-C++ compatibility layer that lets shared Objective-C runtime support code reuse C-front-end-style helper names while actually running against C++ front-end implementations.

## Important APIs/Data Structures
- Bridge function declarations:
- `objcp_start_struct`
- `objcp_finish_struct`
- `objcp_finish_function`
- `objcp_build_function_call`
- `objcp_xref_tag`
- `objcp_comptypes`
- `objcp_begin_compound_stmt`
- `objcp_end_compound_stmt`
- Under `OBJCP_REMAP_FUNCTIONS`, macro remaps replace C helpers such as `start_struct`, `finish_struct`, `finish_function`, `xref_tag`, `comptypes`, `c_begin_compound_stmt`, and `c_end_compound_stmt`.
- Objective-C type metadata macros are also redirected, including `OBJC_TYPE_NAME`, `OBJC_SET_TYPE_NAME`, `TYPE_OBJC_INFO`, `ALLOC_OBJC_TYPE_LANG_SPECIFIC`, and `OBJC_VOID_AT_END`.

## Control Flow
When `OBJCP_REMAP_FUNCTIONS` is defined, any shared support file that includes this header transparently substitutes C++ bridge implementations for the C front-end helpers it expects. That allows files like `objc-runtime-shared-support.cc` and `objc-next-runtime-abi-02.cc` to compile in Objective-C++ mode without pervasive conditional logic.

## Dependencies
- Depends on GCC C++ front-end internals such as `cp_finish_decl`, `LANG_TYPE_CLASS_CHECK`, and `struct lang_type`.
- Consumed only in Objective-C++ builds; the macro layer is inactive otherwise.

## Integration Points
- Included by shared Objective-C runtime support under `#ifdef OBJCPLUS`.
- Provides the main adaptation boundary between Objective-C runtime-generation code and the C++ parser/type system.

## Risks
- Macro remapping is powerful but brittle: call signatures must stay aligned with both the shared callers and the C++ implementations.
- Because remaps override common helper names, include order and preprocessor state matter.
- The layer intentionally “covers up” core helpers, so debugging control flow across language modes can be non-obvious.

## Test/Build Signals
- Compile success in `cc1objplus` is the primary signal.
- Breakage would show up as Objective-C++-only compile errors in shared runtime support, type metadata handling, or function/statement construction.
- Good behavioral coverage requires ObjC++ tests that exercise runtime metadata generation and parser constructs shared with Objective-C.
