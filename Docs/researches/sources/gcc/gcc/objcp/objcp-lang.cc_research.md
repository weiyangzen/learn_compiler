# Research: sources/gcc/gcc/objcp/objcp-lang.cc

## Purpose
This file defines the Objective-C++ language hooks entry points for GCC. It identifies the language kind, customizes a small set of hooks, and adds Objective-C++-specific template-substitution behavior on top of the shared C++/ObjC++ hook layer.

## Important APIs/Data Structures
- Global language selector: `enum c_language_kind c_language = clk_objcxx`.
- `struct lang_hooks lang_hooks = LANG_HOOKS_INITIALIZER`.
- Hook overrides:
- `LANG_HOOKS_NAME` = `"GNU Objective-C++"`
- `LANG_HOOKS_INIT` = `objc_init`
- `LANG_HOOKS_GIMPLIFY_EXPR` = `objc_gimplify_expr`
- `LANG_HOOKS_INIT_TS` = `objcxx_init_ts`
- `objcp_tsubst_expr`: handles Objective-C++ tree nodes during template substitution.
- `c_family_register_lang_features`: registers Objective-C and C++ `__has_feature` / `__has_extension` support.
- `objcxx_init_ts`: initializes Objective-C common tree structures and C++ common tree structures.

## Control Flow
During front-end startup, the language hooks struct is initialized with ObjC++-specific values plus shared hooks from `cp-objcp-common.h`. During template substitution, `objcp_tsubst_expr` intercepts Objective-C-specific tree codes. `MESSAGE_SEND_EXPR` is reconstructed by substituting receiver/argument subexpressions and reusing the selector. `CLASS_REFERENCE_EXPR` substitutes either the referenced type or expression and then resolves it through `objc_get_class_reference`. Unknown nodes fall back to normal C++ processing by returning `NULL_TREE`.

## Dependencies
- Depends on C++ front-end types and template machinery from `cp-tree.h`.
- Uses Objective-C front-end services from `c-family/c-objc.h` and `objc-act.h`.
- Shares hook infrastructure with `cp/cp-objcp-common.h`.

## Integration Points
- Connects ObjC++ parsing and gimplification to the broader GCC language hook system.
- Ensures Objective-C AST forms survive C++ template substitution.
- Registers combined language feature probes for source-level feature testing.

## Risks
- Only a few hooks are overridden here, so behavior is highly dependent on the shared C++/ObjC++ common hook layer remaining compatible.
- Template substitution for Objective-C nodes is specialized and incomplete by design; any new Objective-C-specific tree code would need explicit handling.
- Returning `NULL_TREE` to trigger C++ fallback is correct but easy to misuse if additional partial handling is added later.

## Test/Build Signals
- Build signal is successful compilation of the ObjC++ front end and generation of `gtype-objcp.h`.
- Behavioral signals come from ObjC++ template tests, message-send expressions in templates, class references in templated contexts, and `__has_feature` coverage.
- Regressions would likely show up as ObjC++-only template instantiation failures or gimplification errors.
