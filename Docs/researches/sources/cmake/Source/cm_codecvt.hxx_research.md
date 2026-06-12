# Research: sources/cmake/Source/cm_codecvt.hxx

## Purpose
Declares a custom `std::codecvt` facet used by CMake for output-encoding conversion, with most functionality enabled outside bootstrap builds.

## Important APIs/Data Structures
- `class codecvt : public std::codecvt<char, char, mbstate_t>`.
- Public constructor `codecvt(codecvt_Encoding e)`.
- Overridden protected facet hooks for outbound conversion, unshift, maximum length, and encoding properties.
- Private `State` overlays partial UTF-8 buffering fields onto `mbstate_t`.

## Control Flow
The class is designed for stateful outbound conversion only. The header makes clear that the state object persists across calls through `mbstate_t`, allowing split codepoints to be buffered until complete.

## Dependencies
- `<locale>` and `<cwchar>`.
- Forward declaration of `codecvt_Encoding`.
- Conditional exclusion under `CMAKE_BOOTSTRAP`.

## Integration Points
This facet plugs into standard C++ locale/stream infrastructure, making it usable anywhere CMake wants to imbue a stream with custom output conversion.

## Risks
`std::codecvt` is deprecated in modern C++, so long-term portability may depend on toolchain tolerance. The custom `State` packing assumes small, alignment-free storage inside `mbstate_t`.

## Test/Build Signals
Compile-time coverage should include bootstrap and non-bootstrap configurations. Runtime behavior is validated through stream-conversion tests against the implementation.
