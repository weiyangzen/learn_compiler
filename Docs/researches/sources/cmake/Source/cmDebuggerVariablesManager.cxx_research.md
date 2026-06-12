# Research: sources/cmake/Source/cmDebuggerVariablesManager.cxx

## Purpose
Implements the registry that maps DAP `variablesReference` ids to callback handlers. It is the dispatch table behind debugger variable expansion requests.

## Important APIs/Data Structures
The key APIs are `RegisterHandler`, `UnregisterHandler`, and `HandleVariablesRequest`. Internal state is a single `unordered_map<int64_t, std::function<dap::array<dap::Variable>(...)>>`.

## Control Flow
Variable nodes register a callback under their unique id during construction and unregister it during destruction. When the DAP client asks for a `variablesReference`, `HandleVariablesRequest` looks up the id and either invokes the stored callback or returns an empty array.

## Dependencies
Depends on `cppdap` protocol/types and standard function/unordered-map support. There is no explicit synchronization in this implementation.

## Integration Points
`cmDebuggerVariables` is the sole friend and primary user, while `cmDebuggerThread` routes DAP variable requests through this manager. It is the glue between persistent ids and lazily materialized variable contents.

## Risks
There is no locking, so thread-safety relies on the surrounding debugger code's sequencing. The map also assumes ids remain unique for the lifetime of all active variable nodes.

## Test/Build Signals
The registry is easy to cover with focused tests for registration, dispatch, and missing-id behavior. Concurrency issues would more likely surface under debugger integration tests than unit tests.
