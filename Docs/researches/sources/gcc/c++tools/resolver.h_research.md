# Research: sources/gcc/c++tools/resolver.h

## Purpose
`resolver.h` declares `module_resolver`, the mapper layer between GCC's C++ modules protocol and Cody transport objects. It owns repository state, module-to-file mappings, and the request handlers that answer module repository, import/export, include-translation, and compilation notifications.

## Important APIs/data structures
`module_resolver` derives from `Cody::Resolver`. Core state is `repo`, `ident`, `module_map map`, `fd_repo`, `default_map`, and `default_translate`. Public mutators include `set_default_map`, `set_default_translate`, `set_ident`, `set_repo`, `add_mapping`, and `read_tuple_file`. The key virtual APIs are `ConnectRequest`, `ModuleRepoRequest`, `ModuleExportRequest`, `ModuleImportRequest`, `IncludeTranslateRequest`, `ModuleCompiledRequest`, `GetCMISuffix`, and helper `cmi_response`.

## Control flow
The header defines the contract rather than implementation flow. A caller configures repository defaults and tuple-file mappings, then Cody drives the virtual request methods as protocol messages arrive. `ConnectRequest` can return a replacement resolver instance, while module/import/export paths likely funnel through `cmi_response` and repository state.

## Dependencies
Direct dependencies are `cody.hh`, plus C++ `string` and `map` outside in-compiler builds. The class depends on Cody naming and override signatures.

## Integration points
`server.cc` constructs `module_resolver`, loads tuple files through `read_tuple_file`, sets `repo`, and passes the resolver into `Cody::Server`. Other integration points are whatever Cody client/server protocol expects from `Cody::Resolver`.

## Risks
This file exposes several policy toggles but no invariants beyond signatures. Incorrect repository setup, stale mappings, or mismatched Cody protocol versions can break resolution behavior. `fd_repo` ownership also implies lifecycle sensitivity in the unseen implementation.

## Test/build signals
Build signals are straightforward: successful compilation requires `cody.hh` and compatible Cody/GCC declarations. Runtime validation comes indirectly from module import/export server tests, tuple-file parsing tests, and end-to-end C++ modules mapper exercises.
