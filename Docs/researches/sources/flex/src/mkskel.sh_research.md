# Research: sources/flex/src/mkskel.sh

## Purpose
This shell script converts a language-specific skeleton template (`*-flex.skl`) into a C include fragment containing quoted string literals. It is part of the build-time pipeline that bakes backend skeletons into `skeletons.c`.

## Important APIs/Data Structures
- Positional interface:
  - `lang`
  - `srcdir`
  - `m4`
  - `version`
- Processing steps:
  - version validation via `case`
  - `m4` preprocessing with `FLEX_MAJOR_VERSION`, `FLEX_MINOR_VERSION`, and `FLEX_SUBMINOR_VERSION`
  - final `sed` pass that escapes characters and renders each line as `  "..." ,`

## Control Flow
1. The script validates that exactly four arguments were supplied.
2. It strips any package suffix from the version string and rejects anything that is not numeric-dot formatted.
3. It splits the version into major/minor/subminor components via `IFS=.`
4. It rewrites skeleton macro names through `sed`, runs `m4 -P` with version defines and include path, then post-processes the output into C string literal lines.
5. Lines beginning with `%#` are removed from the final baked skeleton.

## Dependencies
- External tools:
  - POSIX shell
  - `sed`
  - `cut`
  - `printf`
  - `m4`
- Consumes `"$srcdir/${lang}-flex.skl"` and produces text intended to be included into generated C sources.

## Integration Points
- Feeds directly into the baked arrays included by `skeletons.c` through generated headers like `cpp-flex.h`, `c99-flex.h`, and `go-flex.h`.
- Encodes version constants used by skeleton properties and conditional backend behavior.

## Risks
- Assumes a three-part dotted version; malformed or shorter versions can break `m4` define expectations.
- The macro-renaming `sed` pipeline is fragile because it relies on placeholder naming conventions staying stable between skeleton source and generated include form.
- Quoting and escaping mistakes here would not fail at compile time until `skeletons.c` includes the generated headers.

## Test/Build Signals
- This is a build-time asset-generation script rather than a runtime path.
- Any backend skeleton compilation failure or missing property in `skeletons.c` is a signal to inspect this script and the generated `*-flex.h` artifacts.
- Tests covering alternate emit backends indirectly validate the generated skeleton arrays produced through this script.
