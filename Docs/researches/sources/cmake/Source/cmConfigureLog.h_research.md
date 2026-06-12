# Research: sources/cmake/Source/cmConfigureLog.h

## Purpose
Declares the configure-event logging utility that writes structured YAML records under a chosen log directory.

## Important APIs And Data Structures
The main APIs are `IsAnyLogVersionEnabled`, `EnsureInit`, `BeginEvent`/`EndEvent`, array/object delimiters, `WriteValue` overloads, and text-block writers. Internal members show the persistence model: one output file stream, indentation tracking, enabled log versions, and a JSON `StreamWriter` used as a quoting/escaping helper.

## Control Flow
The header suggests a manual streaming protocol: open lazily, begin an event, emit nested objects/arrays and values, then end the event. That protocol is important because callers are responsible for balanced begin/end operations around nested payloads.

## Dependencies
It depends on `cmsys/FStream.hxx`, `cm/string_view`, STL containers, and a forward declaration of `Json::StreamWriter` plus `cmMakefile`.

## Integration Points
The makefile parameter on `BeginEvent` reveals that logs are meant to capture source-context metadata, not just arbitrary text. The class is therefore part of configure-time diagnostics rather than a generic logging abstraction.

## Risks
The streaming API is stateful and order-dependent. Because the class writes directly to a shared file stream and keeps indentation as mutable state, misuse by callers could produce malformed YAML without compile-time protection.

## Test/Build Signals
The presence of version filtering in the public interface indicates feature-gated logging behavior that can be tested externally. The API surface also exposes enough structure to validate serialized output for arrays, objects, maps, lists, and text blocks.
