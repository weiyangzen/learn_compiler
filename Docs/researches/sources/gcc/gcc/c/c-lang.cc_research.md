# Research: sources/gcc/gcc/c/c-lang.cc

## Purpose
`c-lang.cc` is the C frontend’s language-hook definition unit. It identifies the frontend as GNU C, selects shared C/ObjC initialization hooks, installs a few C-specific overrides, and provides small hook implementations for SARIF language tagging, feature registration, and optional selftests.

## Important APIs/data structures
- Global `enum c_language_kind c_language = clk_c;` establishes the active frontend language kind.
- Preprocessor hook bindings define how `struct lang_hooks lang_hooks = LANG_HOOKS_INITIALIZER;` is instantiated.
- `const char *c_get_sarif_source_language(const char *)` returns the SARIF `artifact.sourceLanguage` value.
- `void c_family_register_lang_features()` delegates feature registration to `c_register_features()`.
- `selftest::run_c_tests()` exists under `CHECKING_P`.
- Imported hook providers:
  - `c_objc_common_init` from `c-objc-common.h`
  - `c_common_init_ts`
  - `c_get_substring_location`
  - `c_get_sarif_source_language`
  - `selftest::run_c_tests`

## Control flow
Most of the file is declarative hook setup:
1. Include the C frontend, hook, pragma, and parser headers needed for hook references.
2. Set `c_language` to `clk_c`.
3. Override selected `LANG_HOOKS_*` macros before building the final `lang_hooks` object.
4. Instantiate `lang_hooks` with `LANG_HOOKS_INITIALIZER`.

Runtime behavior is minimal:
- `c_get_sarif_source_language` ignores its parameter and returns `"c"`.
- `c_family_register_lang_features` simply forwards to `c_register_features`, which lives in `c-objc-common.cc`.
- In checking builds, `run_c_tests` calls `c_family_tests()` and leaves a placeholder for additional C-specific tests.

## Dependencies
- `c-tree.h` for C frontend core types and `c_language_kind`.
- `langhooks.h` and `langhooks-def.h` for hook macro infrastructure and `struct lang_hooks`.
- `c-objc-common.h` for shared hook definitions and `c_objc_common_init`.
- `c-family/c-pragma.h` and `c-parser.h` for referenced C-family support hooks.
- Generated `gtype-c.h` is included at the end for GCC’s GTY/type machinery.

## Integration points
- This file is the C frontend’s entry into GCC’s language-independent hook system.
- `LANG_HOOKS_INIT` and `LANG_HOOKS_INIT_TS` wire the C frontend into common initialization and type-system setup.
- SARIF emission uses `c_get_sarif_source_language` to label source artifacts as C.
- `__has_feature` / `__has_extension` integration flows through `c_family_register_lang_features` into the shared feature table in `c-objc-common.cc`.
- Selftest infrastructure calls `run_c_tests` only in checking-enabled builds.

## Risks
- The hook table is mostly macro-driven; accidental mismatches between macro overrides and available function signatures can cause compile failures or subtle wrong-hook registration.
- `run_c_tests` currently contains no C-specific assertions beyond the shared C-family test suite, so regressions unique to this frontend may not be caught here.
- Because many hooks are inherited from `c-objc-common.h`, changes there can alter C frontend behavior without edits in this file.

## Test/build signals
- Compile-time signal is strong because hook signatures and macro contracts are type-checked when `lang_hooks` is instantiated.
- Runtime signal comes from successful frontend initialization, SARIF output labeling, and `__has_feature` behavior.
- Checking builds should exercise `selftest::run_c_tests`, though the file itself contributes only the shared `c_family_tests()` invocation.
