# Research: sources/gcc/gcc/go/gofrontend/go-dump.cc

## Purpose
- `go-dump.cc` implements registration and enablement for frontend debug dump flags of the form `-fgo-dump-XXX`. It provides a tiny global registry that lets individual dump sites advertise themselves and later be enabled by command-line parsing or driver glue.

## Important APIs/Data Structures
- The file owns a process-global singly linked list rooted at the internal `Go_dump* dumps`.
- `Go_dump::Go_dump(const char* name)` registers each dump descriptor by prepending it to the global list.
- `Go_dump::enable_by_name(const char* name)` scans the registry and toggles matching dump flags, with special handling for the name `"all"`.
- `go_enable_dump(const char* name)` is the C ABI wrapper exposed to non-C++ frontend glue.

## Control Flow
- Static or global `Go_dump` instances are constructed during program startup or object initialization, automatically linking themselves into `dumps`.
- When the driver asks to enable a dump, `enable_by_name` linearly scans the list, marks matching entries enabled, and returns whether any match existed.
- The exported C wrapper converts the boolean result into `1` or `0`, matching the surrounding GCC-style option callback pattern.

## Dependencies
- The implementation includes `go-system.h` for core utilities and `go-c.h` for `GO_EXTERN_C`.
- It depends only on `strcmp` and the `Go_dump` declaration from `go-dump.h`; there are no AST or backend dependencies here.

## Integration Points
- Any frontend subsystem can declare a `Go_dump` instance and later query `is_enabled()` to gate AST or IR dumps.
- `go.cc` eventually calls `Gogo::dump_ast`, which is one consumer of the broader dump infrastructure even though this file itself is only the option registry.
- Command-line or backend option glue reaches this file through the exported `go_enable_dump` symbol.

## Risks
- Registration order is unspecified because dumps are stored in an unordered linked list built from static initialization. That is fine for lookup, but it means behavior that depends on enumeration order would be fragile.
- The registry is global and mutable with no synchronization. It assumes single-threaded compiler setup.
- Unknown dump names fail softly by returning `0`, so silent misconfiguration is possible unless callers diagnose missing names.

## Test/Build Signals
- The C wrapper symbol is a clear link-time integration point for option parsing code.
- Constructor-based registration means build success alone does not validate runtime behavior; integration testing needs at least one dump declaration plus an enable request.
- The implementation is small and assertion-free, so the main signals are whether declared dump names can be enabled and whether `"all"` toggles every registered dump.
