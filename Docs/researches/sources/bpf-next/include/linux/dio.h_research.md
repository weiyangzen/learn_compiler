# Research: sources/bpf-next/include/linux/dio.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dio.h`
Purpose: HP300 DIO bus definitions for legacy hardware discovery and driver binding. It models devices, the single DIO bus, resource layout, ID constants, and driver registration helpers.

Important symbols: `struct dio_dev`, `struct dio_bus`, `struct dio_driver`, `struct dio_device_id`, resource/ID macros (`DIO_IDOFF`, `DIO_SIZE`, `DIO_ENCODE_ID`, `DIO_WILDCARD`), a long table of DIO/DIO-II IDs, and APIs such as `dio_register_driver()` and `dio_find()`. Dependencies include generic device model pieces and HP300 architecture headers like `asm/hp300hw.h`.

Integration role: architecture code enumerates boards and exposes them via `dio_bus`, while drivers match on `dio_device_id` and use `dio_request_device()` plus per-device drvdata helpers. Risks: heavy architecture coupling, no real DIO-II support despite macros, and lots of hardware assumptions encoded as register offsets and select-code address formulas.

Study notes: much of the file is documentation-by-constants; the comments around address layout and select codes are essential for understanding the bus.
