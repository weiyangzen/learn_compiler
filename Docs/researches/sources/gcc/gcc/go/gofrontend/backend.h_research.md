# Research: sources/gcc/gcc/go/gofrontend/backend.h

## Purpose
`backend.h` defines the abstract contract between the Go frontend and a concrete code-generation backend. It specifies every type, expression, statement, variable, label, function, and export-data operation the frontend may request.

## Important APIs/data structures
- Opaque backend-owned handle classes are forward-declared: `Btype`, `Bexpression`, `Bstatement`, `Bfunction`, `Bblock`, `Bvariable`, and `Blabel`.
- `Backend::Btyped_identifier` packages a name, `Btype*`, and `Location` for function signatures, struct fields, and interface methods.
- Type construction APIs cover primitive types, pointers, functions, structs, arrays, named types, placeholder/circular types, and layout queries such as `type_size`, `type_alignment`, and `type_field_offset`.
- Expression APIs cover constants, variable refs, indirection, conversion, function code pointers, addressing, field/index access, constructors, calls, and conditionals.
- Statement APIs cover expression/init/assignment/return/if/switch/compound/exception-handler statements.
- Block APIs cover creation, population, and block-as-statement conversion.
- Variable APIs distinguish global, local, parameter, static-chain, temporary, implicit, and immutable-struct cases, with flag bits such as `variable_address_is_taken`, `variable_is_external`, `variable_is_hidden`, `variable_is_common`, `variable_in_unique_section`, and `variable_is_constant`.
- Function APIs distinguish declarations from definitions and encode properties through flag bits like `function_is_visible`, `function_is_inlinable`, `function_no_split_stack`, `function_does_not_return`, `function_in_unique_section`, and `function_only_inline`.
- Utility hooks `write_global_definitions` and `write_export_data` are the final serialization interfaces from frontend to backend.

## Control flow
- The header describes a staged lowering protocol rather than implementing one.
- Frontend code first asks the backend to build types and placeholders, then expressions/statements/blocks, then declares variables and functions, and finally seals bodies via `function_set_parameters` and `function_set_body`.
- Placeholder methods (`placeholder_*` plus `set_placeholder_*`) encode a two-phase fixup path for recursive/circular Go types that do not map directly to C/C++ declarations.
- Initialization flows are split explicitly: globals and implicit variables are created first, then optionally initialized with separate `*_set_init` calls.
- Export data bypasses the normal AST/backend IR path and is streamed directly through `write_export_data`.

## Dependencies
- Includes GMP/MPFR/MPC headers because arbitrary-precision numeric constants are passed directly into backend constant constructors.
- Depends on `operator.h` and location infrastructure for operator selection and source mapping.
- Uses STL containers and strings heavily in method signatures, making them part of the ABI between frontend and backend implementations.

## Integration points
- Every major frontend subsystem eventually targets this interface: type lowering, expression lowering, statement lowering, closure/static chain setup, defer handling, constant emission, descriptor emission, and export-data section writing.
- `export.cc` integrates directly through `Stream_to_section::do_write`, which calls `Backend::write_export_data`.
- Escape analysis affects how callers set variable flags such as `variable_address_is_taken` and whether values stay local or require heap-oriented lowering later in codegen.
- Placeholder and circular-type hooks are the bridge between frontend Go type recursion rules and backend implementation constraints.

## Risks
- This is a very wide interface; any backend implementation drift will surface as semantic bugs rather than localized failures.
- Two-phase creation APIs require strict call ordering. Missing `set_placeholder_*`, `*_set_init`, `function_set_parameters`, or `function_set_body` calls can leave backend objects incomplete.
- Flag semantics are subtle and partially overlapping, especially for visibility/common/constant handling, so callers and implementers must interpret them identically.
- Many methods return pointers with no ownership documentation here; lifetime and interning policy are delegated to backend implementations.
- The contract encodes Go-specific behavior in comments rather than types, so regressions can come from misunderstanding those conventions during backend maintenance.

## Test/build signals
- Primary signal is compile-time conformance: any concrete backend must implement this full pure-virtual interface.
- Cross-subsystem builds are also a signal because the frontend exercises almost every method family during normal compilation.
- Export-data generation provides an additional runtime signal through `write_export_data`, since broken backend section plumbing will disrupt import/export behavior even if code generation still compiles.
