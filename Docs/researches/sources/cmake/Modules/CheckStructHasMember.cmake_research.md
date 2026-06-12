# Research: sources/cmake/Modules/CheckStructHasMember.cmake

## Purpose
Checks whether a named member exists in a specific struct by compiling generated source that includes the requested headers and dereferences the candidate member.

## Important APIs/Data Structures
There is no top-level function declaration in the excerpted scan because the module is macro-driven, but the important data are `_CHECK_STRUCT_MEMBER_SOURCE_CODE`, inferred `_lang`, `_INCLUDE_FILES`, and the caller-controlled type/member/header arguments.

## Control Flow
The module determines the language, assembles include directives, generates a source snippet that accesses the requested struct member, and compiles it under the current required definitions and includes. The result is cached for later configure decisions.

## Dependencies
It depends on whichever C-family language is selected, on the provided include list being sufficient to declare the struct, and on any necessary feature macros being supplied in `CMAKE_REQUIRED_DEFINITIONS`.

## Integration Points
Projects use it when adapting to OS or libc structure-layout differences, for example conditional code around fields added in newer platform headers.

## Risks
Struct-member probes are brittle with incomplete types, macro-guarded fields, and platform-dependent header order. A compile failure can come from missing prerequisites rather than absence of the member itself.

## Test/Build Signals
The cached result variable is the main signal, supported by compile probe success or failure in the configure log.
