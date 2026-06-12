# Research: sources/cmake/Source/cmXCode21Object.h

## Purpose
Declares a `cmXCodeObject` specialization for Xcode project format version 21 output.

## Important APIs/Data Structures
- `cmXCode21Object(PBXType ptype, Type type, std::string id);`
- Overrides `PrintComment`.
- Adds two static `PrintList` overloads that operate on `std::vector<std::unique_ptr<cmXCodeObject>>`.

## Control Flow
The class extends the base object model only at serialization time: construction selects a version, `PrintComment` customizes inline comments, and `PrintList` controls sectioned output ordering.

## Dependencies
- Inherits from `cmXCodeObject`.
- Uses standard memory and container types for owned object collections.

## Integration Points
This header is consumed by the Xcode generator components that decide which object serializer to instantiate for a given project format version.

## Risks
The specialization assumes ownership containers of `unique_ptr<cmXCodeObject>`, unlike some base-class APIs that use raw pointers, so call sites need to match the expected collection form.

## Test/Build Signals
Compilation depends on base-class compatibility. Functional tests are indirect through generated Xcode project text.
