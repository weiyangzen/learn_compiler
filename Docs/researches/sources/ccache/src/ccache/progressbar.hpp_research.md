# Research: sources/ccache/src/ccache/progressbar.hpp
## Purpose
Declares a simple thread-safe progress bar abstraction for stdout-based maintenance operations.

## Important APIs/Data Structures
- Constructor `explicit ProgressBar(const std::string& header)`
- `void update(double value)`
- Stores a mutex, header string, terminal width, terminal capability flag, and current value cache.

## Control Flow
- No inline logic besides member defaults; quantization and rendering live in the implementation.

## Dependencies
- Depends on mutexes, strings, and fixed-width integers.

## Integration Points
- Used by CLI maintenance flows that can report numeric progress from storage walkers.

## Risks
- The API assumes normalized `[0.0, 1.0]` progress values; callers must respect that contract.

## Test/Build Signals
- The stored `m_current_value` cache indicates repeated updates are expected and should not spam the terminal.
