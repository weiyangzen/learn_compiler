# Research: sources/coccinelle/globals/flag.mli

## Purpose
This interface publishes Coccinelle’s general-purpose global flags and execution context shared across parsing, matching, scripting, and CLI orchestration.

## Important APIs/Data Structures
- `scanner` type and ref.
- Toolchain path refs.
- Current-file and directory refs.
- Virtual rule APIs: `set_defined_virtual_rules`, `reset_virt`.
- C++ mode type and setter.
- Parallelism refs and `UnreadableFile` exception.
- Attribute-name registry.

## Control Flow
The interface shows that most behavior is ref-driven, with a small number of helper functions for structured mutation.

## Dependencies
It is intentionally lightweight in types, which makes it easy to import across many subsystems.

## Integration Points
The main CLI driver is the dominant writer, while parsers, matchers, and scripting helpers are the dominant readers.

## Risks
The broad mutable surface makes it easy for unrelated subsystems to become coupled through global state.

## Test/Build Signals
Option coverage and embedded-run reset behavior are the main runtime signals for this interface.
