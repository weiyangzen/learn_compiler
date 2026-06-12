# Research: sources/cmake/Tests/RunCMake/XcFramework/create-executable-target.cmake

## Purpose
Consumer scenario that models XCFramework linking through an imported target instead of a raw path variable. It lets the test cover `IMPORTED_LOCATION` resolution and target-based linking.

## Important APIs/Data Structures
Uses `add_library(mylib IMPORTED STATIC)`, `set_property(TARGET mylib PROPERTY IMPORTED_LOCATION ${MYLIB_LIBRARY})`, then links `myexe` and `myconsuminglib` against the imported target.

## Control Flow
After platform-specific Xcode attribute setup, the script creates an imported `mylib` target bound to `${MYLIB_LIBRARY}` and then links two consumer targets against it.

## Dependencies
Depends on the same sample sources as `create-executable.cmake` plus the imported-target abstraction supported by the generator.

## Integration Points
Used by the `create-executable-target-*` wrapper matrix and by the target-link-phase variant.

## Risks
Imported-target resolution can diverge from raw-path linking, so this file specifically protects that code path.

## Test/Build Signals
Successful builds show that imported-target metadata correctly points into the chosen XCFramework slice.
