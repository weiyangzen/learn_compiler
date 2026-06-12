# Research: sources/gcc/libcc1/findcomp.cc

## Purpose
This file implements compiler executable discovery for the GDB-side libcc1 library. It scans the current `PATH`, matches entries against a prepared regular expression, and returns the first suitable compiler driver path.

## Important APIs/Data Structures
- Helper class `scanner` wraps `opendir`, `readdir`, and `closedir`.
- Helper function `search_dir(const regex_t &, const std::string &, std::string *)` searches one directory for a matching executable name.
- Helper class `tokenizer` splits `PATH` on `:`, preserving empty segments as `"."`.
- Public API `find_compiler(const regex_t &, std::string *)`.

## Control Flow
1. `find_compiler` reads `PATH` from the environment and returns `false` immediately if unset.
2. It tokenizes the path string into directories.
3. Each directory is scanned with `search_dir`, which iterates over directory entries and calls `regexec`.
4. On the first match, the output path is assembled as `dir + DIR_SEPARATOR + filename` and returned.
5. If no directory yields a match, the function returns `false`.

## Dependencies
- Uses POSIX directory APIs from `<dirent.h>` and regex support from `xregex.h`.
- Depends on GCC/libiberty support headers for `DIR_SEPARATOR` and system compatibility.
- Declares its external interface in `findcomp.hh`.

## Integration Points
- Consumed by higher-level compiler-selection logic on the GDB side, notably via `compiler` abstractions referenced from `gdbctx.hh`.
- Acts as the fallback mechanism when a direct driver filename is not supplied.
- Its return value seeds the argument vector later passed to `execvp`.

## Risks
- It does not verify executability, only filename regex match and directory presence.
- The scan returns the first regex match in directory iteration order, which may not be deterministic across filesystems.
- `PATH` parsing assumes Unix-style `:` separation and current-directory semantics for empty segments.

## Test/Build Signals
- Build signal: depends on regex and directory APIs being available in the host build.
- Runtime signal: compiler launch failures can originate from incorrect matches here even if later fork/exec code is correct.
- This logic is indirectly exercised whenever libcc1 has to locate `gcc`/`g++` drivers automatically.
