# Research: sources/gcc/gcc/cp/contracts.h

## Purpose

`contracts.h` is the public frontend interface for GCC's C++26 contracts implementation. It defines the contract-related enums, tree access macros, lightweight inline helpers, and function declarations that the rest of the C++ frontend uses to create, inspect, attach, emit, and lower contract nodes.

## Important APIs/Data Structures

The header's core data definitions are the enums:

- `contract_assertion_kind`, which classifies assertions as precondition, postcondition, or contract assertion.
- `contract_evaluation_semantic`, which encodes ignore/observe/enforce/quick-enforce behavior.
- `detection_mode`, which distinguishes ordinary predicate failure from exceptions thrown while evaluating the predicate.
- `contract_match_kind`, which lets copy/remap operations select all contracts, only preconditions, or only postconditions.

Most structural access is macro-based because contract nodes are stored as ordinary GCC trees. Examples include `CONTRACT_CHECK`, `CONTRACT_ASSERTION_KIND`, `CONTRACT_EVALUATION_SEMANTIC`, `CONTRACT_CONDITION`, `CONTRACT_COMMENT`, `CONTRACT_STD_SOURCE_LOC`, and `POSTCONDITION_IDENTIFIER`. Declaration-oriented macros such as `DECL_HAS_CONTRACTS_P`, `DECL_PRE_FN`, `DECL_POST_FN`, `DECL_IS_PRE_FN_P`, `DECL_IS_POST_FN_P`, and `DECL_IS_WRAPPER_FN_P` expose the side associations created in `contracts.cc`.

The header also exports the main frontend API surface from `contracts.cc`, including parse-time builders (`grok_contract`, `finish_contract_specifier`, `finish_contract_condition`, `update_late_contract`), declaration state management (`set_fn_contract_specifiers`, `get_fn_contract_specifiers`, `update_contract_arguments`), postcondition utilities (`make_postcondition_variable`, `rebuild_postconditions`, `check_postcondition_result`), function-emission hooks (`start_function_contracts`, `maybe_apply_function_contracts`, `finish_function_outlined_contracts`, `set_contract_functions`), call/wrapper hooks (`maybe_contract_wrap_call`, `emit_contract_wrapper_func`), and lowering/runtime hooks (`maybe_emit_violation_handler_wrappers`, `build_contract_check`, `init_contracts`).

Inline helpers `contract_const_wrapper_p`, `strip_contract_const_wrapper`, `contract_ignored_p`, `contract_evaluated_p`, and `contract_terminating_p` provide fast classification without forcing callers to know the exact tree layout or semantic numbering.

## Control Flow

The header does not implement the contract pipeline itself, but it codifies the control-flow boundaries used by the implementation. Parsing code uses the declared builders to create contract AST nodes and finish conditions. Declaration logic uses the storage and redeclaration APIs to preserve contract specifiers across merges. Function finishing code uses the start/apply/finish hooks to inject or outline checks. Genericization and TU finalization use `build_contract_check` and `maybe_emit_violation_handler_wrappers` to lower those AST nodes into executable control flow.

The inline semantic predicates influence branching elsewhere in the frontend. For example, `contract_ignored_p` and `contract_evaluated_p` determine whether a contract should emit any checking behavior at all, while `contract_terminating_p` distinguishes terminating modes from observe-mode behavior that continues after calling the violation handler.

## Dependencies

`contracts.h` depends on GCC tree internals and C++ frontend declarations already visible through the surrounding include graph. It includes `<cstdint>` directly because the enums are ABI-relevant and explicitly sized as `uint16_t`.

Its macros assume the tree node operand layout for `ASSERTION_STMT`, `PRECONDITION_STMT`, and `POSTCONDITION_STMT`, as well as language-specific declaration flags like `CONTRACT_HELPER` and `DECL_CONTRACT_WRAPPER`, which come from the broader C++ frontend tree definitions.

## Integration Points

This header is the contract feature's handshake point between parser, semantic analysis, declaration management, function body rewriting, genericization, and runtime wrapper emission. Any frontend code that needs to recognize a contract node or ask whether a function has attached contracts uses these macros or declarations rather than reaching into `contracts.cc` internals.

It also acts as the ABI boundary inside GCC between tree representation and lowering logic. The operand-index macros define how contract metadata is encoded in tree nodes, so both AST-producing and AST-consuming code must stay consistent with this header.

## Risks

Because the interface is macro-heavy, operand numbering and node-kind assumptions are brittle. If the underlying tree layout changes without updating these macros, callers will silently read or write the wrong fields.

The enums are marked as needing to match related definitions in the standard `<contracts>` header. That means value changes are not just local refactors; they can break interoperation with generated runtime objects and handler wrappers.

The header also exposes many declaration-side hooks without encapsulating their side-map backing storage. That keeps the interface lightweight, but it means callers must respect ordering constraints established in `contracts.cc`, especially around deferred parsing, return-type deduction, and wrapper/helper construction.

## Test/Build Signals

The header itself has little executable logic, but it encodes several signals that tests should cover indirectly:

- Evaluation semantic transitions through `CES_IGNORE`, `CES_OBSERVE`, `CES_ENFORCE`, and `CES_QUICK`.
- Tree-shape distinctions between assertion, precondition, and postcondition nodes via `CONTRACT_P`, `CONTRACT_CONDITION_P`, `PRECONDITION_P`, and `POSTCONDITION_P`.
- Helper/wrapper declaration roles via `DECL_IS_PRE_FN_P`, `DECL_IS_POST_FN_P`, and `DECL_IS_WRAPPER_FN_P`.

Because the header declares nearly the entire contracts frontend surface, successful builds of code exercising parse-time, wrapper generation, and genericization paths are the practical signal that this interface still matches `contracts.cc`.
