# Research: sources/ccache/src/ccache/util/types.hpp
## Purpose
This header defines a reusable callback alias for streaming byte consumption without locking callers into a specific container type.

## Important APIs/Data Structures
The sole exported type is `using DataReceiver = std::function<void(std::span<const uint8_t> data)>;`.

## Control Flow
There is no runtime behavior in the header. The callback type is used by producer functions such as `read_fd` to push byte spans incrementally.

## Dependencies
It depends on `<cstdint>`, `<functional>`, and `<span>`.

## Integration Points
`file.hpp` and `file.cpp` use `DataReceiver` for descriptor streaming, which lets callers process input chunk-by-chunk rather than forcing eager buffering.

## Risks
The abstraction uses `std::function`, so type erasure and potential heap allocation are part of the contract. Callers must also respect that the span is only valid for the duration of the callback.

## Test/Build Signals
The main signal is successful integration with `read_fd` and any callback-based readers. There is no independent runtime logic here.
