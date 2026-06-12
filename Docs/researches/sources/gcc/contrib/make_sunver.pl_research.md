# Research: sources/gcc/contrib/make_sunver.pl

## Purpose
Converts a GNU-style symbol version script plus object/archive inputs into a Sun linker compatible version script by expanding patterns into explicit symbol lists.

## Important APIs/Data Structures
`%sym_hash` stores visible global/weak symbols collected from input objects. `@OBJECTS` and `@SHAREDOBJS` normalize archive, libtool, and shared-object inputs. State variables such as `$glob`, `$in_extern`, `$current_version`, `$matches_attempted`, and `$matched_symbols` track how each stanza should be interpreted.

## Control Flow
The script first normalizes input file arguments, then scans symbols using `/usr/bin/elfdump` when present or `readelf -s -W` otherwise, filtering out local, hidden, and undefined entries. It streams through the GNU map file, preserving comments and structure, rewriting `extern "C++"` blocks into comments, expanding glob or demangled-C++ patterns against `%sym_hash`, and inserting a dummy hidden symbol for otherwise-empty versions to avoid weak-version semantics.

## Dependencies
Requires Perl modules `FileHandle`, `File::Basename`, and `IPC::Open2`. External tool dependencies are `elfdump` or GNU `readelf`, plus GNU `c++filt` for demangled C++ matching.

## Integration Points
Fits into GCC/libtool or Solaris packaging workflows where GNU mapfiles need Sun `ld` syntax. It consumes real build artifacts, so it sits after compilation and before shared-library linking or packaging.

## Risks
The parser deliberately rejects unsupported mapfile constructs, so newer GNU linker syntax can fail hard. The C++ path demangles every collected symbol per pattern and can be expensive on large symbol sets, and it depends on GNU-specific mangling support.

## Test/Build Signals
No dedicated test file is listed. Build-time confidence comes from strict validation of symbol-table rows, explicit failure on unknown mapfile lines, and generated header comments documenting the exact invocation.
