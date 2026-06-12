# Research: sources/gcc/include/gcc-cp-fe.def

## Purpose
This file is the full method manifest for the GCC C++ front-end interface used by debugger-side consumers. It defines the vtable entry order and signatures for an extensive API that can recreate C++ namespaces, classes, templates, functions, expressions, lambdas, and other language constructs inside GCC.

## Important APIs/data structures
The surface is broad. Scope management methods include `push_namespace`, `push_class`, `push_function`, `reactivate_decl`, `pop_binding_level`, and helpers for inline namespaces and using directives. Declaration/type creation includes `build_decl`, `define_cdtor_clone`, `get_decl_type`, `get_type_decl`, `add_friend`, pointer/reference/member-pointer builders, array/qualified/complex/vector builders, primitive-type getters, and class/enum construction via `start_class_type`, `start_closure_class_type`, `build_field`, `finish_class_type`, `start_enum_type`, and `finish_enum_type`. Template support includes starting template parameter scopes plus builders for type, value, and template-template parameters, dependent typenames and expressions, and template specializations. Expression support covers literals, decl expressions, unary/binary/ternary expressions, casts, expression lists, `new`, calls, lambda expressions, and `static_assert`.

## Control flow
The API is highly stateful. Clients enter scopes, declare names, optionally reactivate previously known locals, build incomplete entities, then finish them once members or parameters are known. Template and local-scope comments document ordering constraints: earlier same-name locals may need to be declared before later discriminator-bearing declarations, and template parameter scopes close when a matching template declaration is built.

## Dependencies
Like the C FE manifest, this file depends on the includer defining `GCC_METHOD0` through `GCC_METHOD7` and on surrounding type declarations from `gcc-cp-interface.h`, including `gcc_decl`, `gcc_type`, `gcc_expr`, `gcc_utempl`, argument-array structs, and symbol-flag enums.

## Integration points
`gcc-cp-interface.h` expands this file into `struct gcc_cp_fe_vtable`, so it is a direct ABI definition between GDB/libcc1 clients and GCC's C++ front end. The comments also show deep integration with GCC name lookup, mangling conventions, constructor/destructor clone handling, and debugger-driven reconstruction of local scopes and templates.

## Risks
This is the riskiest interface in the subset because it encodes a large amount of C++ semantic protocol in comments rather than types. Misordered calls can yield invalid scopes or ODR-sensitive declarations. Special-function naming, clone definitions, template-dependent entities, and local-scope reactivation all rely on exact conventions. Because it is a vtable manifest, even benign-looking signature drift would break ABI consumers.

## Test/build signals
The header itself signals ABI discipline: entry points are appended and comments define naming conventions. Validation should include end-to-end expression-compilation tests for namespaces, class hierarchies, member functions, overloaded operators, templates, lambdas, and constructor/destructor clone definitions, plus compatibility checks that old clients still interoperate with newer vtables.
