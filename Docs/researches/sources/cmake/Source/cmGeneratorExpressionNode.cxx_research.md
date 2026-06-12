# Research: sources/cmake/Source/cmGeneratorExpressionNode.cxx

## Purpose
This file is the concrete execution catalog for generator expressions. It implements shared helpers for nested evaluation and diagnostics, defines the large set of built-in expression nodes, and publishes the string-to-node registry used by the evaluator.

## Important APIs/Data Structures
- `cmGeneratorExpressionNode::EvaluateDependentExpression(...)` reparses and reevaluates a dependent property or nested generator-expression string while propagating context-sensitivity flags back into the outer evaluation.
- `cmGeneratorExpressionNode::GetNode(std::string const& identifier)` looks up operator names in a static `std::map<std::string, cmGeneratorExpressionNode const*>`.
- `void reportError(...)` is the shared fatal diagnostic helper that stamps `eval->HadError` and emits `"Error evaluating generator expression"` messages.
- The file defines many static node instances, including:
  - boolean and comparison nodes such as `AND`, `OR`, `NOT`, `BOOL`, `STREQUAL`, `EQUAL`
  - string/list/path nodes such as `STRING`, `LIST`, `PATH`, `FILTER`, `REMOVE_DUPLICATES`, `JOIN`
  - context nodes such as `CONFIG`, `COMPILE_LANGUAGE`, `LINK_LANGUAGE`
  - target/source/fileset/property nodes such as `TARGET_PROPERTY`, `TARGET_OBJECTS`, `SOURCE_PROPERTY`, `FILE_SET_PROPERTY`
  - nested evaluation nodes `GENEX_EVAL` and `TARGET_GENEX_EVAL`
  - link-structure nodes `LINK_LIBRARY`, `LINK_GROUP`, `HOST_LINK`, `DEVICE_LINK`
- Several nodes use local helper structures, regex validators, and transient containers such as `cmList`, `std::unordered_map`, and policy-driven evaluation branches.

## Control Flow
At the shared-helper level, `EvaluateDependentExpression(...)` creates a fresh `cmGeneratorExpression`, parses the dependent string, applies quiet/buildsystem flags from the outer evaluation, evaluates the compiled expression in the current context, and propagates `HadContextSensitiveCondition`, `HadHeadSensitiveCondition`, and `HadLinkLanguageSensitiveCondition` back to the caller.

Concrete node `Evaluate(...)` implementations are mostly pure transformations from evaluated parameter strings to output strings, but a significant subset inspect target context and DAG state. For example:
- `GenexEvaluator`-derived nodes create a child `cmGeneratorExpressionDAGChecker` when a head target exists, reject self-referential or cyclic nested `GENEX_EVAL` traversals, and then invoke `EvaluateDependentExpression(...)`.
- `CompileOnlyNode` and `LinkOnlyNode` consult DAG-checker flags to decide whether their payload should survive in a transitive-property-only traversal.
- `TargetPropertyNode` is a major integration hub. It validates signatures, resolves the target, detects special property names, consults `IsTransitiveProperty(...)`, creates a child DAG checker, fetches direct property values, and for transitive properties recursively evaluates the local property plus linked-target contributions.
- Link-centric nodes such as `LINK_LIBRARY`, `LINK_GROUP`, `HOST_LINK`, and `DEVICE_LINK` validate that they are being used during the correct link-property evaluation mode and then rewrite payloads into tagged list forms consumed downstream.

At the end of the file, `GetNode(...)` publishes the static registry that maps textual identifiers like `"TARGET_FILE"`, `"GENEX_EVAL"`, `"FILE_SET_EXISTS"`, and `"SHELL_PATH"` to their singleton node instances.

## Dependencies
- Core evaluation types: `cmGenExContext.h`, `cmGenExEvaluation.h`, `cmGeneratorExpression.h`, `cmGeneratorExpressionDAGChecker.h`, and `cmGeneratorExpressionEvaluator.h`.
- Build graph and target model: `cmGeneratorTarget.h`, `cmComputeLinkInformation.h`, `cmGeneratorFileSet.h`, `cmLinkItem.h`, `cmTarget.h`, `cmSourceFile.h`, `cmMakefile.h`, `cmGlobalGenerator.h`, `cmLocalGenerator.h`.
- Utility layers: `cmList`, `cmStringAlgorithms`, `cmSystemTools`, `cmPolicies`, `cmCMakePath`, `cmCMakeString`, `cmsys::RegularExpression`, and more.
- Diagnostics flow through `cmake.h` and `cmMessageType.h`.

## Integration Points
- `cmGeneratorExpressionEvaluator.cxx` depends on `GetNode(...)` and `reportError(...)` to execute parsed syntax trees.
- `cmGeneratorExpressionDAGChecker` is threaded through complex nodes to police recursion and expose evaluation mode.
- Many nodes reach into `cmGeneratorTarget` APIs for property resolution, transitive interface traversal, artifact lookup, linker-language data, and runtime DLL queries.
- `EvaluateDependentExpression(...)` forms the bridge between one node’s string result and a fresh nested parse/evaluate cycle.

## Risks
- The file is nearly six thousand lines and centralizes a very broad feature surface, so subtle node changes can alter semantics far beyond the edited node.
- Registry correctness is manual: forgetting to register a new static node or mismatching the identifier string makes the feature silently unreachable except for the unknown-expression error.
- Several nodes enforce context restrictions through the DAG checker rather than type-safe APIs; callers that fail to provide the right checker state can get misleading runtime diagnostics.
- Nested reparse-and-evaluate behavior means property strings are effectively executable code. Correct propagation of quiet/buildsystem/sensitivity flags is critical to avoid behavioral drift.

## Test/Build Signals
- The registry enumerates the practical test matrix: boolean, string, list, path, target-artifact, property, source/fileset, compiler, configuration, and link-specific expressions each need coverage.
- Distinct error paths are prominent signals: invalid arity, invalid target/property names, missing targets, recursion through target properties, and misuse of link-only expressions outside link evaluation.
- Bootstrap builds differ because some profiling and third-party JSON support live elsewhere, but this file itself is broadly runtime-portable and heavily coupled to the full generator/target model.
