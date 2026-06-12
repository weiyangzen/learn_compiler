# Research: sources/gcc/gcc/objc/objc-tree.def

## Purpose
This file defines the extra GCC tree codes used by the Objective-C front end. It extends the core `tree.def` universe with Objective-C-specific type, declaration, and expression node kinds.

## Important APIs/Data Structures
- Objective-C type codes:
- `CLASS_INTERFACE_TYPE`
- `CLASS_IMPLEMENTATION_TYPE`
- `CATEGORY_INTERFACE_TYPE`
- `CATEGORY_IMPLEMENTATION_TYPE`
- `PROTOCOL_INTERFACE_TYPE`
- Objective-C declaration codes:
- `KEYWORD_DECL`
- `INSTANCE_METHOD_DECL`
- `CLASS_METHOD_DECL`
- `PROPERTY_DECL`
- Objective-C expression codes:
- `MESSAGE_SEND_EXPR`
- `CLASS_REFERENCE_EXPR`
- `PROPERTY_REF`
- `PROPERTY_REF` is documented as a 4-operand expression carrying object, property declaration, prebuilt getter call, and deprecation-warning state.

## Control Flow
This file is consumed by GCC’s tree-code generation machinery. Once compiled into the front end, parsers and semantic actions can allocate and inspect Objective-C-specific nodes. The `PROPERTY_REF` comment explains an important lowering pipeline: modification contexts rewrite it into setter/getter calls early, while remaining occurrences are lowered during ObjC/ObjC++ gimplification by swapping in the pregenerated getter call.

## Dependencies
- Depends on GCC’s `DEFTREECODE` infrastructure and `tree.def` generation process.
- Referenced by Objective-C and Objective-C++ semantic code, including template substitution and gimplification paths.

## Integration Points
- `MESSAGE_SEND_EXPR` is handled in ObjC++ template substitution in `objcp-lang.cc`.
- `PROPERTY_REF` integrates parser output with `build_modify_expr`/`cp_build_modify_expr` and later ObjC/ObjC++ gimplification.
- Type and decl codes underpin Objective-C interface, category, and protocol representations throughout the front end.

## Risks
- Tree code numbering and operand counts must remain stable for generated accessors and switch statements elsewhere.
- `PROPERTY_REF` carries delayed-lowering state; any change to its operand contract could break both modification rewriting and gimplify lowering.
- The file is declarative, so inconsistencies are often discovered only through downstream semantic breakage.

## Test/Build Signals
- Build signal is successful regeneration/compilation of tree code tables.
- Behavioral signals come from Objective-C parsing, property dot-syntax lowering, message sends, and ObjC++ template substitution involving custom tree nodes.
- Regressions would usually surface as ICEs, bad operand access, or missed lowering during gimplification.
