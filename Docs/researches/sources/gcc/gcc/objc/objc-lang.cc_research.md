# Research: sources/gcc/gcc/objc/objc-lang.cc

## Purpose
`objc-lang.cc` is the Objective-C frontend’s language-hook registration unit. It tells GCC that this frontend is `clk_objc`, binds a small set of Objective-C-specific hooks, and delegates most shared behavior to the common C/ObjC support layer.

## Important APIs/data structures
- Global `enum c_language_kind c_language = clk_objc;`
- `struct lang_hooks lang_hooks = LANG_HOOKS_INITIALIZER;`
- Hook bindings:
  - `LANG_HOOKS_INIT -> objc_init`
  - `LANG_HOOKS_DECL_PRINTABLE_NAME -> objc_printable_name`
  - `LANG_HOOKS_GIMPLIFY_EXPR -> objc_gimplify_expr`
  - `LANG_HOOKS_INIT_TS -> objc_common_init_ts`
  - `LANG_HOOKS_GET_SARIF_SOURCE_LANGUAGE -> objc_get_sarif_source_language`
- `objc_get_sarif_source_language()` returns the SARIF language tag `"objectivec"`.
- `c_family_register_lang_features()` registers Objective-C-specific `__has_feature`/`__has_extension` features, then invokes generic C feature registration.

## Control flow
- During frontend startup, GCC uses the static `lang_hooks` object configured here.
- Hook initialization routes startup and later frontend callbacks into Objective-C implementations declared in `objc-act.h`.
- Feature registration first installs Objective-C common features via `objc_common_register_features()`, then delegates to `c_register_features()` for base C features.

## Dependencies
- GCC langhook infrastructure: `langhooks.h`, `langhooks-def.h`.
- Common C/Objective-C support: `c/c-objc-common.h`.
- Objective-C frontend hook declarations from `objc-act.h`.

## Integration points
- Acts as the bridge between generic GCC driver/langhook code and Objective-C frontend implementation files.
- Depends on `objc-act.h` for nearly every nontrivial hook bound here.
- Includes generated GC support via `gtype-objc.h`.

## Risks
- This file is intentionally small, so mistakes are high impact: a wrong hook binding changes frontend behavior globally.
- It assumes most functionality is centralized in common C/ObjC layers; any mismatch between those shared hooks and Objective-C-specific state is discovered only at runtime or build time elsewhere.

## Test/build signals
- No tests exist in the file.
- Successful frontend initialization and SARIF emission for Objective-C sources are the direct functional signals.
- Compile-time integration with `LANG_HOOKS_INITIALIZER` and generated `gtype-objc.h` is the main build signal.
