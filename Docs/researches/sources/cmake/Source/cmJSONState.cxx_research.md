# Research: sources/cmake/Source/cmJSONState.cxx

## Purpose
Implements JSON file loading plus location-aware error tracking, so higher-level schema code can report messages with file/line context and caret snippets.

## Important APIs/Data Structures
- `cmJSONState(jsonFile, root)` opens the file, strips BOM, caches the full document text, and runs JsonCpp parsing.
- `AddError`, `AddErrorAtValue`, and `AddErrorAtOffset` accumulate plain or location-aware errors.
- `GetErrorMessage(showContext)` renders combined diagnostics including filename, line, and source context.
- Stack helpers `push_stack`, `pop_stack`, `key`, `key_after`, and `value_after` support higher-level schema traversal.

## Control Flow
Construction handles I/O, BOM stripping, full-document caching, strict JsonCpp parsing, and either structured-error extraction or fallback stream parsing depending on JsonCpp version. Later, schema code calls `AddErrorAtValue` or stack helpers as it traverses nested objects. Location conversion walks the cached document to compute line/column.

## Dependencies
Depends on JsonCpp, `cmsys::FStream`, `cmSystemTools`, and `cmStringAlgorithms`.

## Integration Points
This file underpins the entire helper-based JSON validation stack. Instrumentation query parsing and install-script JSON parsing both depend on it.

## Risks
Error reporting quality depends on the cached `doc` matching the parsed file exactly. The fallback path for older JsonCpp versions loses structured offsets and collapses errors into a coarser message.

## Test/Build Signals
Coverage should validate BOM handling, empty-document rejection, structured parse-error offsets, line/column calculation across CRLF/LF input, and rendered context snippets.
