# Research: sources/cmake/Utilities/Sphinx/apply_qthelp_css_workaround.cmake

## Purpose
This CMake script rewrites generated Qt Help CSS so the resulting `cmake.css` is self-contained. It exists as a workaround for Qt Help consumers that do not reliably honor Sphinx-generated `@import` chains.

## Important APIs/Data Structures
- Input variables: `CSS_DIR` must point at the generated Sphinx `_static` directory.
- In-memory strings `BasicCssContent`, `DefaultCssContent`, and `CMakeCssContent` carry the CSS payload between `file(READ)`, `string(REPLACE)`, and `file(WRITE)` operations.

## Control Flow
- The script reads `basic.css` unconditionally.
- If `default.css` exists, it inlines the full `basic.css` content into `default.css` by replacing the `@import` statement; otherwise it treats `basic.css` as the default content directly.
- It then reads `cmake.css`, replaces its `@import url("default.css")` line with the fully expanded default CSS payload, and writes the rewritten `cmake.css` back to disk.

## Dependencies
- It depends on the generated Sphinx Qt Help asset layout containing `basic.css` and `cmake.css`, with `default.css` optional.
- Its rewrite patterns assume Sphinx still emits the exact `@import url("...")` forms being replaced.

## Integration Points
- This file is invoked from `Utilities/Sphinx/CMakeLists.txt` as part of the `qthelp` post-build command chain.
- It operates directly on generated assets in the Qt Help build directory rather than on source-controlled CSS.

## Risks
- The script is brittle against upstream Sphinx CSS structure changes because it performs exact string replacements rather than parsing CSS.
- Large inlined CSS payloads can make diffs or debugging harder because imports are flattened into one file.

## Test/Build Signals
- A successful Qt Help build producing a readable help viewer stylesheet is the main validation signal.
- Failures usually appear as missing files or broken styling rather than explicit CMake diagnostics.
