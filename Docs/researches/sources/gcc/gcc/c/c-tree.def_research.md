# Research: sources/gcc/gcc/c/c-tree.def

## Purpose
`c-tree.def` declares the additional GCC tree codes that are specific to the C frontend and not shared with the C++ frontend. In the current file contents, it defines exactly one such node kind: `C_TOKEN_VEC`. The file serves as the C frontend's extension point into GCC's global tree-code system described by the comment referencing the shared `tree.def`.

## Important APIs and Data Structures
The substantive payload is:

```c
DEFTREECODE (C_TOKEN_VEC, "c_token_vec", tcc_exceptional, 0)
```

This creates a frontend-specific tree code named `C_TOKEN_VEC`, with printable name `"c_token_vec"`, tree class `tcc_exceptional`, and zero operands. Based on the nearby comment, this node is used to represent a vector of tokens for deferred parsing.

Although `c-tree.def` does not define the backing structure directly, it is paired with the `c_tree_token_vec_struct` and `C_TOKEN_VEC_TOKENS` access macro declared in `c-parser.h`. Together, those files define the code-level identity and storage contract for deferred token vectors.

## Control Flow
This file does not implement runtime control flow. Its role is compile-time code generation/configuration: GCC's tree-code machinery includes `.def` files like this to enumerate legal node kinds, after which other source files can switch on `TREE_CODE` values, size them, allocate them, and check them with macros such as `TREE_CHECK`.

Within the local subset, the comment "Used to represent a vector of tokens for deferred parsing" is the key behavioral signal. It indicates a deferred-control-flow path elsewhere in the frontend where tokens are stored now and parsed later, and `C_TOKEN_VEC` is the tree-node marker that makes that path possible.

## Dependencies
`c-tree.def` depends on GCC's global `DEFTREECODE` inclusion pattern and on the tree-code taxonomy that supplies `tcc_exceptional`. It also depends on consumers elsewhere to provide the actual layout and accessors for `C_TOKEN_VEC` nodes. The top-of-file comment explicitly positions it as an extension layered on top of the standard codes in `tree.def`.

## Integration Points
The main integration point is the deferred-parsing mechanism. `C_TOKEN_VEC` is the tree-code identity that allows code in the C frontend to store token vectors in tree form and later recover them through structures/macros declared outside this file. That means this definition integrates with:
- tree-code generation infrastructure that consumes `.def` files,
- parser/declaration code that builds or checks `C_TOKEN_VEC` nodes,
- the token-vector structure contract exposed in `c-parser.h`.

Because the node is C-frontend-only, it also marks a boundary between shared GCC tree infrastructure and language-specific frontend logic.

## Risks
The file is small, but the contract is rigid. Changing the code name, class, or operand count would ripple into generated enums, checking macros, sizing logic, and any code that assumes `C_TOKEN_VEC` is an exceptional zero-operand node. The definition is also easy to overlook precisely because it is declarative; consumers may break if they evolve the backing structure or access macros without keeping this tree-code definition semantically aligned.

Another risk is under-documentation. The single-line comment states the use case but not ownership, lifetime, or invariants for the stored token vector, so maintainers must recover that from neighboring files.

## Test/Build Signals
The file's primary build signal is whether GCC's tree-code generation and compilation succeed after inclusion. Because it is declarative, failures would typically show up as enum/macro mismatches, missing case handling, or layout/accessor inconsistencies in consumers.

For testing, the strongest signal implied by this file is coverage of deferred parsing paths that materialize and consume token vectors. If those paths fail, `C_TOKEN_VEC` is a likely integration point even though this file itself contains no executable code or selftests.
