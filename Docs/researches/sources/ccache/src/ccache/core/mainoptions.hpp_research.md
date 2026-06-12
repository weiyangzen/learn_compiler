# Research: sources/ccache/src/ccache/core/mainoptions.hpp
## Purpose
Declares the public CLI helper APIs used when `ccache` is invoked for option handling rather than compiler masquerading.

## Important APIs/Data Structures
- `int process_main_options(int argc, const char* const* argv);`
- `std::string get_usage_text(std::string_view ccache_name);`

## Control Flow
- The header contains no logic; it defines the contract that `ccache_main` or other startup code uses to dispatch option-mode execution.

## Dependencies
- Uses only standard string types, keeping the public surface lightweight and avoiding storage/config dependencies in the declaration layer.

## Integration Points
- `process_main_options` is the top-level hook for non-compile commands.
- `get_usage_text` lets callers render usage text consistently without duplicating the template string from the implementation file.

## Risks
- The interface is intentionally small, so any new externally visible CLI helper would widen this header and increase coupling to startup code.

## Test/Build Signals
- Minimal includes and no inline logic mean build risk is low; failures around this file would normally come from missing implementation linkage in `mainoptions.cpp`.
