# Research: sources/gcc/gcc/jit/jit-recording.h

## Purpose
`jit-recording.h` is the core internal IR-recording header for libgccjit. It defines the `recording::context` API used to capture user requests, the full hierarchy of recorded types/expressions/statements/mementos, and the replay-oriented metadata that later drives playback, dumping, reproducer generation, validation, and compilation.

## Important APIs/Data Structures
- `recording::context` is the top-level owner. It records every API action in `m_mementos`, stores options, diagnostics, requested dumps, target info, builtin manager state, and categorized top-level objects such as functions/globals/compound types.
- `memento` is the base class for every recorded object. Key virtuals are `replay_into`, `write_to_dump`, `write_reproducer`, and `make_debug_string`.
- Type hierarchy:
  - `type` base class with qualification/pointer/vector helpers, type comparison, `dereference`, and playback access.
  - Concrete types include `memento_of_get_type`, `memento_of_get_pointer`, qualifier wrappers (`memento_of_get_const`, `..._volatile`, `..._restrict`, `..._aligned`), `vector_type`, `array_type`, `function_type`, and compound types (`struct_`, `union_`).
- Object and declaration nodes:
  - `field`, `bitfield`, `fields`
  - `param`, `function`, `block`, `global`, `local`, `top_level_asm`
- Expression nodes:
  - constants, `memento_of_typeinfo`, string/vector literals, `ctor`
  - `unary_op`, `binary_op`, `comparison`, `cast`, `bitcast`
  - call nodes `base_call`, `call`, `call_through_ptr`
  - memory/aggregate access nodes such as `array_access`, `vector_access`, field access, dereference, address-of, `function_pointer`
- Statement/control-flow nodes:
  - `statement`, `eval`, `assignment`, `assignment_op`, `comment`
  - terminators `conditional`, `jump`, `return_`, `switch_`, `extended_asm_goto`
  - auxiliary nodes `case_`, `asm_operand`, `output_asm_operand`, `input_asm_operand`, `extended_asm`, `extended_asm_simple`
- Utility concepts:
  - `requested_dump`
  - `type_info_type`
  - `rvalue_visitor`
  - `precedence`
  - `types_kinda_same(...)`
- Global declarations:
  - `target_function_types`
  - reproducer string tables for unary/binary operators.

## Control Flow
The file encodes a two-phase architecture. First, client-facing API calls into `recording::context` create strongly typed memento objects and append them with `record`. Context methods such as `new_function`, `new_call`, `new_global`, `new_case`, and option setters grow the in-memory recording while also maintaining side tables for dumps, diagnostics, and type caches. Second, later compilation walks these recorded objects through `replay_into(replayer *)`, turning them into playback objects in dependency order. Many classes carry special-case replay behavior to preserve ordering constraints; `location::playback_location`, for example, may replay itself early because statements can reference a location that was recorded later. Control-flow structure is represented explicitly by `function` owning `block`s, blocks owning ordered `statement`s, and statement subclasses exposing successor blocks for CFG validation and DOT dumping.

## Dependencies
- Internal JIT headers: `jit-common.h`, `jit-logging.h`, `jit-target.h`.
- GCC diagnostics and public API headers: `diagnostic-core.h`, `libgccjit.h`.
- Forward dependencies on playback/replayer, dump, reproducer, builtins manager, and timer abstractions.
- STL components such as `std::string`, `std::vector`, and `std::unordered_map`.
- GCC utilities such as `auto_vec`, `wide_int`, assertions, and pretty-printing via included transitive headers.

## Integration Points
- It is the main internal contract between the public libgccjit API layer and the playback/compiler backend.
- `recording::context::compile`, `compile_to_file`, and `populate_target_info` connect recording to actual code generation and target metadata collection.
- Dump/reproducer hooks (`dump_to_file`, `dump_reproducer_to_file`, `write_to_dump`, `write_reproducer`) make the same IR reusable for diagnostics and bug reproduction.
- `function::validate`, `block::validate`, and rvalue-scope checks imply companion implementation code enforces semantic correctness before replay.
- `target_info` integration and `target_function_types` show that target-dependent builtins are threaded through the recording layer rather than added only at playback time.

## Risks
- The hierarchy is large and heavily pointer-based; ownership and ordering are manual and depend on the enclosing context lifetime.
- Replay assumes recorded dependencies are available in the right order, with ad hoc exceptions such as locations.
- Many methods expose raw pointers and mutable internals, which increases flexibility but reduces encapsulation.
- Type equality and copy logic are nontrivial, especially for qualifiers, vectors, arrays, and function types; subtle mismatches could surface as replay or validation bugs.
- `context` aggregates many concerns at once: recording, diagnostics, option storage, target info, and dump management. That centralization makes it powerful but high-risk for regression.

## Test/Build Signals
- The file is a major compile-time dependency surface because it declares most internal JIT IR classes.
- Debug assertions (`gcc_assert`, `gcc_unreachable`) indicate expected invariants around context ownership and type behavior.
- Validation, DOT dumping, reproducer emission, and debug-string generation provide multiple non-codegen signals that can be exercised by tests.
- The presence of platform-independent declarations only means runtime correctness depends heavily on companion `.cc` implementations not shown here.
