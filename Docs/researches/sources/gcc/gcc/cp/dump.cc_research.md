# Research: sources/gcc/gcc/cp/dump.cc

## Purpose

`dump.cc` is the C++ frontend adapter for GCC’s tree-dump framework. It teaches the generic dumper how to render C++-specific declaration, type, statement, and expression nodes so frontend dumps contain access control, inheritance, virtual-function, template, exception, and overload information that would otherwise be invisible to the generic tree printer.

## Important APIs/Data Structures

`cp_dump_tree(void *dump_info, tree t)` is the file’s main exported API and the only non-static entry point. It receives the generic dump context plus a `tree` node and either handles the node directly or falls back to `c_dump_tree`.

`dump_access(dump_info_p di, tree t)` is a local helper that normalizes access specifiers into dump fields, emitting `"prot"`, `"priv"`, or `"pub"` via `dump_string_field`.

`dump_stmt(dump_info_p di, const_tree t)` is the common statement helper. It adds source line information for nodes whose expressions carry locations.

The rest of the file is structured as a `switch` over `TREE_CODE`, not as standalone data structures. The implementation knows about C++-specific tree shapes such as `TYPE_BINFO`, `OVERLOAD`, `PTRMEM_CST`, `AGGR_INIT_EXPR`, thunk metadata, namespace aliases, template instantiation lists, and OpenMP/C++ statement nodes.

## Control Flow

`cp_dump_tree` starts by computing `TREE_CODE(t)` and adding a language tag for declarations whose `DECL_LANGUAGE` is not C++. It then switches on the node code and emits C++-specific fields before optionally delegating to the generic dumper.

For identifiers and pointer-to-member types, the function exits early after emitting the C++-specific shape because those nodes need specialized labels such as operator names, conversion targets, and pointer-to-member class/pointed-to types.

Class and union dumping is more involved. For record/union nodes that represent classes, the function emits the vptr field, marks template specializations, and, unless `TDF_SLIM` is active, walks `TYPE_BINFO` with `BINFO_BASE_ITERATE` to dump each base class, its virtualness, and access control. Base-as-subobject record nodes are treated specially and point back to their containing type.

Declaration cases enrich generic dumps with semantic annotations. `FIELD_DECL` and member `VAR_DECL` include access and mutability; `FUNCTION_DECL` includes overloaded-operator/member/construction/destruction/conversion/global-init/global-fini metadata, while thunk functions dump fixed and virtual adjustment offsets plus the wrapped function body.

Template and overload nodes expose their internal linked structures: `TEMPLATE_DECL` dumps result, instantiations, specializations, and parameter sets; `OVERLOAD` dumps the overloaded name and, outside slim mode, every candidate via `lkp_iterator`.

Statement and expression nodes such as `TRY_BLOCK`, `EH_SPEC_BLOCK`, `HANDLER`, `IF_STMT`, `RANGE_FOR_STMT`, `USING_STMT`, `CLEANUP_STMT`, `OMP_DEPOBJ`, `THROW_EXPR`, `MUST_NOT_THROW_EXPR`, and `AGGR_INIT_EXPR` emit named child links to preserve C++-specific AST structure in dumps. After these targeted cases run, unhandled details are delegated to `c_dump_tree`.

## Dependencies

The file depends on `cp-tree.h` for C++-specific tree accessors and node predicates, and on `tree-dump.h` for the generic dump API, dump flags, and output helpers like `dump_child`, `dump_string_field`, and `dump_int`.

It is otherwise intentionally light on dependencies: there is no symbol-table logic, no parsing state, and no backend integration. This keeps the unit focused on presentation of already-built frontend trees.

## Integration Points

`dump.cc` plugs the C++ frontend into GCC’s shared dump infrastructure. Any compiler option or internal path that asks for tree dumping of C++ IR can route through `cp_dump_tree` to get richer output.

Within the listed sources, `decl2.cc` integrates with this subsystem indirectly through `dump_tu`, which begins a dump stream and dumps `global_namespace`. That means the completeness and accuracy of `cp_dump_tree` directly affect translation-unit dumps emitted at the end of C++ parsing.

The file also serves developers and tests rather than generated code. Its primary consumers are dump-file readers, debugging workflows, and tests that match dumped tree structure.

## Risks

The main risk is representational drift: when new C++ tree forms or flags are added elsewhere in the frontend, this file can silently become stale and omit information from dumps. That does not usually break compilation, but it degrades one of the main observability tools used to debug frontend behavior.

Because the dumper sometimes returns early for specialized nodes, mistakes in those branches can hide generic child traversal that `c_dump_tree` would otherwise provide. A missing `dump_child` in one of these early returns can make a dump look structurally simpler than the real AST.

The file also encodes policy around `TDF_SLIM`. If a change accidentally ignores slim mode or dumps too much data through base or overload iteration, dump output volume and test baselines can change substantially.

## Test/Build Signals

The clearest test signal is dump-based regression coverage. Any option or test that compares C++ tree dumps depends on this file for stable field names like `accs`, `spec`, `note`, `base`, `parm`, `body`, and `decl`.

The file’s use of `TDF_SLIM` branches and specialized node iteration indicates that both slim and full dump modes matter for validation.

There are no local asserts or GTY hooks here, so failures are more likely to appear as changed dump text or missing debugging information than as hard runtime crashes. That makes golden-file dump tests especially important for this unit.
