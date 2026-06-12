# Research: sources/gcc/include/simple-object.h

## Purpose
This header defines a minimal object-file read/write abstraction intended to satisfy GCC use cases without depending on the full BFD stack. It supports reading existing objects, extracting sections and attributes, creating compatible output objects, and copying LTO debug sections.

## Important APIs/Data Structures
The interface revolves around opaque handles: `simple_object_read`, `simple_object_attributes`, `simple_object_write`, and `simple_object_write_section`. Read-side APIs are `simple_object_start_read`, `simple_object_find_sections`, `simple_object_find_section`, and `simple_object_release_read`. Attribute APIs are `simple_object_fetch_attributes`, `simple_object_attributes_merge`, and `simple_object_release_attributes`. Write-side APIs are `simple_object_start_write`, `simple_object_write_create_section`, `simple_object_write_add_data`, `simple_object_write_to_file`, `simple_object_release_write`, and `simple_object_copy_lto_debug_sections`.

## Control Flow
The read path begins with `simple_object_start_read` on an open descriptor and optional archive offset/segment constraint. Clients can enumerate sections with a callback or perform targeted lookup by name. To produce output, callers fetch attributes from an existing object, possibly merge compatibility constraints, start a write handle from those attributes, create sections, append data, then emit the final object to a descriptor and release resources. Debug-section copying is a specialized shortcut layered on top of those primitives.

## Dependencies
The header depends on `<stddef.h>`, `<sys/types.h>`, and optionally `<unistd.h>`. It also assumes backend implementations for specific object formats, with Mach-O called out explicitly through the `segment_name` parameter.

## Integration Points
This is a bridge layer for GCC and LTO tooling that need lightweight section I/O, especially around generated object files and debug-section preservation. It integrates with archive members through the `offset` parameter and with platform-specific object models through backend-selected implementations hidden behind the opaque types.

## Risks
The API cannot create an object file from scratch; write handles must be seeded from previously fetched attributes. Several lifetime rules are explicit: the input descriptor must remain open, non-copied write buffers must outlive the write handle, and section enumeration callbacks can stop iteration early. Error reporting is split between string messages and `errno`-style integers, so callers need disciplined handling of both.

## Test/Build Signals
The comments define multiple observable contracts worth testing: archive-offset-relative section offsets, early termination from `simple_object_find_sections`, attribute merge rejection for incompatible files, and Mach-O segment filtering behavior. The presence of `simple_object_copy_lto_debug_sections` is also a direct build-pipeline signal for LTO/debug integration.
