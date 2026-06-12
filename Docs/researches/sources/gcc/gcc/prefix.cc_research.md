# Research: sources/gcc/gcc/prefix.cc

## Purpose
`prefix.cc` translates GCC-internal installation paths into externalized runtime paths. It canonicalizes separators, resolves `@KEY` and `$ENV` prefixes, optionally consults the Win32 registry, and lets callers override the configured standard prefix.

## Important APIs/Data Structures
- `update_path(const char *path, const char *key)`: main exported routine; always returns a heap-allocated string.
- `set_std_prefix(const char *prefix, int len)`: replaces the default configured prefix used by subsequent translations.
- Internal helpers:
  - `get_key_value(char *key)`: resolves a logical key via registry, environment, or `std_prefix`.
  - `translate_name(char *name)`: repeatedly expands leading `@...` or `$...` markers.
  - `save_string`, `tr`: allocation and in-place character translation helpers.
  - `lookup_key` on Win32 with registry support.
- Global state: `static const char *std_prefix = PREFIX;` stores the current effective configured prefix.

## Control Flow
- `update_path` first checks whether `path` starts with `std_prefix` as a directory boundary. If so, and `key` is provided, it prefixes the suffix with `@key` or uses `$...` directly, then passes the result to `translate_name`.
- `translate_name` loops until the string no longer begins with `@` or `$`, expanding:
  - `@KEY` via `get_key_value`
  - `$KEY` via `getenv`
  - fallback to `PREFIX` when lookup fails.
- After translation, `update_path` canonicalizes embedded `dir/../` segments with an access-based guard, then applies host-specific canonicalization hooks and separator normalization.
- `set_std_prefix` updates the global prefix by copying the supplied bytes into heap storage.

## Dependencies
- Core runtime support from `config.h`, `system.h`, and `coretypes.h`.
- Public interface from `prefix.h`.
- Target-specific path behavior from `common/common-target.h`, specifically `targetm_common.always_strip_dotdot`.
- Optional Win32 registry logic under `_WIN32` and `ENABLE_WIN32_REGISTRY`, with `windows.h` and `advapi32` APIs.

## Integration Points
- Exposed through `prefix.h` with C linkage because the Ada frontend calls these routines using C convention.
- Depends on the compile-time `PREFIX` macro, so build configuration materially changes runtime translation behavior.
- Supports package keys like `@GCC`, `@BINUTIL`, or `@GNU`, making it a shared path-relocation helper rather than a GCC-only string utility.
- Uses environment variables and, on Windows, registry lookups, so it bridges compiler runtime behavior with host installation state.

## Risks
- The logic intentionally rewrites filesystem paths in-place and on the heap; ownership mistakes by callers would leak or double-free.
- Path canonicalization around `..` is conservative and access-sensitive; changing that logic risks breaking relocatable installs or incorrectly collapsing intended path components.
- `std_prefix` is mutable global state, so ordering matters if multiple clients call `set_std_prefix`.
- Platform divergence is significant: Win32 registry resolution and separator normalization create behavior differences that Unix-only testing will not cover.

## Test/Build Signals
- The file comment explicitly requires compilation with `-DPREFIX=...`; missing that macro is a direct build integration risk.
- Win32 registry support is conditional, and the file notes that it requires linking with `advapi32.dll`.
- There are no local selftests; meaningful signals come from successful path relocation on configured platforms and from compilation under both registry-enabled and non-registry configurations.
