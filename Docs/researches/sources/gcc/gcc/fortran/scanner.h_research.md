# Research: sources/gcc/gcc/fortran/scanner.h

## Purpose
`scanner.h` is a minimal public declaration header for the Fortran scanner's include-directory bookkeeping. It exposes the linked-list type used to record search paths and exports the two global list heads that other front-end code can inspect or populate.

## Important APIs and Data Structures
- `gfc_directorylist` is the only data structure declared here. It is a singly linked list node with:
  - `char *path`: filesystem path string,
  - `gfc_directorylist *next`: next entry in search order,
  - `bool use_for_modules`: whether the directory is eligible for module lookup,
  - `bool warn`: whether missing-directory warnings should be emitted for this entry.
- `extern gfc_directorylist *include_dirs, *intrinsic_modules_dirs;` exposes the two scanner-owned global lists:
  - `include_dirs` for regular include search directories,
  - `intrinsic_modules_dirs` for intrinsic module lookup directories.

## Control Flow
- The header itself contains no executable control flow. Its role in runtime flow is indirect:
  - option-processing code or scanner helpers allocate and chain `gfc_directorylist` nodes,
  - scanner logic later traverses `include_dirs` and `intrinsic_modules_dirs` to validate directories and search for included files,
  - teardown code eventually frees the same linked lists.
- Because the list heads are exported as globals rather than encapsulated behind accessors, all participating code must preserve list invariants manually: valid `next` links, owned `path` strings, and consistent search ordering.

## Dependencies
- The header assumes `bool` is already available from previously included GCC/system headers; it does not include standard headers on its own.
- It also relies on the consumer having compatible declarations for any scanner functions that manipulate these globals, since this header intentionally publishes only the data structure and externs.

## Integration Points
- `scanner.cc` defines the storage for `include_dirs` and `intrinsic_modules_dirs` and is the canonical implementation that allocates, validates, traverses, and frees `gfc_directorylist` chains.
- Command-line and option-handling code integrates through these globals when adding `-I`-style include paths or intrinsic module search directories.
- Include-file resolution paths ultimately depend on the `use_for_modules` and `warn` bits declared here, so changes to this struct shape affect file loading, diagnostics, and dependency generation.

## Risks
- The header exposes mutable global state instead of an abstract API. Any code that writes these lists incorrectly can corrupt include search order, leak memory, or desynchronize warning behavior.
- Since the header omits function prototypes and supporting includes, consumers must include it in the right broader compilation context. Reordering includes or isolating the header could surface missing-type issues.
- Structural changes to `gfc_directorylist` are ABI-sensitive within the front end because both scanner implementation and any other direct consumers must agree on layout.

## Test/Build Signals
- There are no direct tests or compile-time assertions in this header.
- Practical validation comes from scanner behaviors implemented in `scanner.cc`: include path insertion, missing-directory diagnostics, successful include/module resolution, and clean teardown of the exported lists.
- Because this header is so small, the strongest build signal is whether all translation units that include it still compile after any field or declaration change.
