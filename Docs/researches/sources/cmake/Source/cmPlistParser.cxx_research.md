# Research: sources/cmake/Source/cmPlistParser.cxx

- Purpose: Implements plist-to-JSON conversion by invoking Apple’s `plutil` and parsing its stdout.
- Important APIs/data structures: `cmParsePlist` builds a `cmUVProcessChainBuilder`, runs `/usr/bin/plutil -convert json -o - <file>`, checks `chain.GetStatus(0).ExitStatus`, and feeds `chain.OutputStream()` into `Json::Reader`.
- Control flow: The function starts the process chain, waits synchronously, bails out on nonzero exit status or JSON parse failure, and otherwise returns the parsed `Json::Value`.
- Dependencies: Uses `cmUVProcessChain`, `cmUVStream`, and JsonCpp.
- Integration points: Bridges native Apple plist tooling with CMake’s cross-platform JSON consumption patterns.
- Risks: Hard-codes `/usr/bin/plutil`, so non-Apple or sandboxed environments will fail; no stderr is surfaced, which makes failures opaque to callers.
- Test/build signals: Platform-specific tests should validate successful parsing of representative plists and nullopt returns for missing files, bad plist content, or absent `plutil`.
